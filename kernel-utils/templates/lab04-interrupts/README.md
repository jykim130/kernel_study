# Lab 04. I/O 접근과 인터럽트 (I/O Access and Interrupts)

Lab 03의 문자 장치 드라이버를 **진짜 하드웨어(PC 키보드 컨트롤러 i8042)**와 연결합니다.
키를 누를 때마다 발생하는 IRQ 1에 핸들러를 등록하고, 스캔코드를 읽어 버퍼에 모은 뒤 `/dev/kbd`로 읽게 합니다.
I/O 포트 예약(`request_region`), 인터럽트 핸들러(`request_irq`), 포트 읽기(`inb`),
인터럽트 컨텍스트와 프로세스 컨텍스트 사이의 동기화(`spin_lock`/`spin_lock_irqsave`)를 다룹니다.

- 원문: [UPB SO2 Lab 04 - I/O access and Interrupts](https://linux-kernel-labs.github.io/refs/heads/master/labs/interrupts.html)
- 원본 출처: [linux-kernel-labs/linux](https://github.com/linux-kernel-labs/linux) `a251a60`의 `tools/labs/templates/interrupts` (GPL-2.0)
- 원본은 Linux 5.10.14 기준이고, 이 실습 환경은 Linux 5.15.2입니다.
- 이 디렉토리(`templates/lab04-interrupts/`)의 소스에는 **정답이 들어 있습니다.** 풀이는 `make skels`로 만든 `labs/lab04-interrupts/`에서 합니다.

## Lab 03과 다른 점

| | Lab 03 | Lab 04 |
| --- | --- | --- |
| 모듈 | `kernel/so2_cdev.c` | **`kbd.c`** 한 파일에 TODO 1→5 |
| 사용자 프로그램 | `user/so2_cdev_test.c` | 없음 (`cat`, `echo`만 사용) |
| 장치 파일 | `mknod /dev/so2_cdev c 42 0` | `mknod /dev/kbd c 42 0` |
| 부팅 | `make boot` | **`make boot-gui`** (키보드 입력용 QEMU 창) |
| 입력 | 시리얼 콘솔 | 명령은 시리얼 콘솔, **키 입력은 QEMU 창** |

```txt
lab04-interrupts/
├── Makefile    labs/ 안에서 make로 모듈만 빌드할 때 사용
├── Kbuild
└── kbd.c       풀이할 드라이버 (TODO 1~5)
```

## 준비

**스켈레톤 생성:** 처음 한 번 실행합니다. 이미 있는 파일은 덮어쓰지 않습니다.

```bash
make skels LAB=lab04-interrupts
```

TODO가 한 파일에 누적되므로, 중간 문제부터 시작하려면 `TODO=n`을 씁니다.
예를 들어 `TODO=3`으로 만들면 TODO 1~2의 정답이 채워진 상태로 생성됩니다.

```bash
make skels LAB=lab04-interrupts TODO=3   # 문제 3(버퍼 저장)부터 시작
```

## 공통 절차

빌드 명령은 Ubuntu VM의 `kernel-utils/`에서 실행합니다.

```bash
make lab LAB=lab04-interrupts   # kbd.ko 빌드 후 게스트로 전달할 준비
make update-image               # 첫 부팅이면 make image
make boot-gui
```

### 왜 boot-gui인가

평소 쓰는 시리얼 콘솔에서 친 글자는 시리얼 포트(`ttyS0`, IRQ 4)로 들어가고, PS/2 키보드(i8042, IRQ 1)로는 가지 않습니다.
그래서 시리얼 콘솔에서 아무리 타이핑해도 이번 실습의 핸들러는 불리지 않습니다.
`make boot-gui`는 게스트 화면(VGA)을 보여 주는 QEMU 창을 띄우고, 시리얼 콘솔은 원래 터미널에 그대로 둡니다.
원본 실습도 같은 이유로 QEMU 그래픽 창에서 키를 입력합니다.

| 어디 | 무엇 | 하는 일 |
| --- | --- | --- |
| 원래 터미널 | 시리얼 콘솔 (지금까지와 같음) | 로그인, `insmod`, `cat`, `dmesg` 등 명령 실행 |
| 새로 뜬 QEMU 창 | 게스트의 VGA 화면 | **창을 클릭하고 키를 누르면** PS/2 키보드 입력 → IRQ 1 발생 |

- **Ubuntu VM의 데스크톱 터미널**에서 실행합니다. SSH로 접속한 터미널에는 창을 띄울 화면이 없어서 `make boot-gui`가 오류를 내고 멈춥니다.
- QEMU 창에서 로그인할 필요는 없습니다. 화면 내용과 상관없이 키를 누르기만 하면 인터럽트가 발생합니다.
- 창에서 마우스가 빠져나오지 않으면 `Ctrl+Alt+G`를 누릅니다.

### 창을 띄울 수 없을 때 (SSH 접속): sendkey

평소처럼 `make boot`로 부팅한 뒤, QEMU 모니터의 `sendkey`로 PS/2 키보드 입력을 넣습니다.
`sendkey`는 키를 눌렀다 떼므로 핸들러가 두 번(누름·뗌) 불립니다.

```txt
Ctrl-a c            ← QEMU 모니터로 전환 ((qemu) 프롬프트가 나옴)
(qemu) sendkey h
(qemu) sendkey i
Ctrl-a c            ← 다시 게스트 콘솔로
```

`make boot-gui`에서도 원래 터미널에서 `Ctrl-a c`로 같은 모니터를 쓸 수 있습니다.

### 게스트에서

`root` / `kernel`로 로그인한 뒤 Lab 03 모듈을 내리고 장치 파일을 만듭니다.
kbd도 major 42를 쓰므로 `so2_cdev`가 적재되어 있으면 장치 번호 등록이 실패합니다.
`/dev`는 부팅할 때마다 새로 만들어지므로 `mknod`는 **부팅할 때마다 한 번씩** 실행합니다.

```bash
lsmod | grep so2_cdev && rmmod so2_cdev
mknod /dev/kbd c 42 0
ls -l /dev/kbd                  # 첫 글자 c(문자 장치), "42, 0" 확인
cd /root/labs/lab04-interrupts
```

로그는 아래처럼 봅니다. `pr_info` 메시지가 시리얼 콘솔에 바로 찍힐 수도 있으며, 입력 중에 끼어들어도 입력에는 문제가 없습니다.

```bash
dmesg -C            # 이전 로그 지우기
insmod kbd.ko
# (QEMU 창에서 키 몇 개 입력)
dmesg
```

코드를 고쳐 다시 빌드할 때는 게스트에서 `poweroff`로 QEMU를 종료한 뒤 위 절차를 반복합니다.
게스트가 멈추면 원래 터미널에서 `Ctrl-a`를 누르고 손을 뗀 뒤 `x`를 누르거나, QEMU 창을 닫습니다.

## 0. 코드 탐색 (코드 작성 없음)

**목표:** 이번 실습에서 쓸 API의 정의와, 진짜 키보드 드라이버가 같은 API를 어떻게 쓰는지 확인합니다.
`kernel-utils/linux-5.15.2/`에서 실행합니다.

```bash
grep -n "^struct resource {" include/linux/ioport.h
grep -n "define request_region" include/linux/ioport.h
grep -n "^request_irq" include/linux/interrupt.h
grep -rn "BUILDIO" arch/x86/include/asm/io.h | head
grep -n "i8042_setup_kbd" drivers/input/serio/i8042.c
grep -n "atkbd_interrupt" drivers/input/keyboard/atkbd.c
```

**확인할 것**
- `struct resource`는 예약된 범위 하나를 어떻게 표현하는가?
- `request_region`, `request_irq`는 실제로 어떤 함수를 부르는가?
- x86의 `inb()`는 어떤 CPU 명령이 되는가?
- `i8042_setup_kbd()`는 IRQ 1을 어떤 플래그로 등록하는가? 그것이 이번 실습에 왜 중요한가?
- `atkbd_interrupt()`는 무엇을 하는 함수인가?

## 1. I/O 포트 예약 (TODO 1)

**목표:** I/O 포트를 `kbd`라는 이름으로 예약하고 해제합니다. 이미 예약된 범위를 요청하면 실패하는 것을 확인합니다.

| 매크로 | 값 | 의미 |
| --- | --- | --- |
| `KBD_MAJOR`, `KBD_MINOR` | 42, 0 | 장치 번호 |
| `MODULE_NAME` | `"kbd"` | 예약·등록할 때 쓸 이름 |
| `I8042_KBD_IRQ` | 1 | 키보드 IRQ 번호 |
| `I8042_DATA_REG` | `0x60` | 데이터 레지스터 |
| `I8042_STATUS_REG` | `0x64` | 상태 레지스터 |

**할 일**
1. 게스트에서 `cat /proc/ioports`로 `0060`, `0064`가 이미 어떤 이름으로 예약되어 있는지 확인합니다.
2. **TODO 1:** `kbd_init()`에서 `I8042_DATA_REG`와 `I8042_STATUS_REG`를 각각 1개씩 `MODULE_NAME`으로 예약하고, `kbd_exit()`에서 해제합니다.
   예약에 실패하면 `-EBUSY`를 반환하고, 앞에서 예약한 것은 풀고 나갑니다. 빌드해서 적재해 봅니다.
3. 실패를 확인했으면 `I8042_DATA_REG + 1`(`0x61`)과 `I8042_STATUS_REG + 1`(`0x65`)을 예약하도록 바꿉니다. 해제할 때도 같은 주소를 씁니다.

```bash
insmod kbd.ko
grep kbd /proc/ioports          # 0061-0061 : kbd, 0065-0065 : kbd
rmmod kbd
grep kbd /proc/ioports          # 아무것도 안 나와야 함
```

**확인할 것**
- 2번에서 `insmod`는 어떤 오류를 냈고, 왜 실패했는가?
- `0x61`을 예약했다고 `0x60`을 읽지 못하게 되는가? 문제 3에서 `0x60`을 읽을 수 있는 이유는?
- `kbd_exit()`에서 `release_region`을 빼먹으면 어떻게 되는가?

## 2. 인터럽트 핸들러 등록 (TODO 2)

**목표:** IRQ 1에 내 핸들러를 원래 키보드 드라이버와 함께(`IRQF_SHARED`) 등록하고, 키를 누를 때마다 불리는 것을 확인합니다.

**할 일**
1. **TODO 2:** `kbd_interrupt_handle()`을 만듭니다. 지금은 메시지만 출력하고 `IRQ_NONE`을 반환합니다.
2. **TODO 2:** `kbd_init()`에서 `request_irq()`로 등록합니다. 플래그는 `IRQF_SHARED`, 이름은 `MODULE_NAME`, `dev_id`는 `&devs[0]`입니다.
3. **TODO 2:** 등록에 실패하면 앞에서 예약한 포트와 장치 번호를 해제합니다. `kbd_exit()`에서는 같은 `dev_id`로 `free_irq()`를 호출합니다.
4. 적재한 뒤 **QEMU 창을 클릭하고** 키를 몇 번 누릅니다. 이어서 시리얼 콘솔에서도 글자를 쳐 보고 비교합니다.

```bash
dmesg -C
insmod kbd.ko
grep -E "^ *1:" /proc/interrupts    # IRQ 1 줄: i8042, kbd
# (QEMU 창에서 키 몇 번 입력)
dmesg
grep -E "^ *1:" /proc/interrupts    # 숫자가 늘었는지
```

**확인할 것**
- `/proc/interrupts`의 IRQ 1 줄에는 무엇이 보이는가?
- 키를 한 번 눌렀다 떼면 핸들러는 몇 번 불리는가?
- 시리얼 콘솔에서 친 글자는 왜 핸들러를 부르지 않는가? `/proc/interrupts`의 어느 줄이 늘어나는가?
- 우리 핸들러는 왜 `IRQ_NONE`을 반환할까? `IRQ_HANDLED`를 반환하면 원래 드라이버가 실행되지 않을까?
- `IRQF_SHARED`를 주면서 `dev_id`를 `NULL`로 넘기면 어떻게 되는가?

**막히면:** 키를 눌러도 메시지가 없으면 QEMU 창에 입력 포커스가 있는지, `make boot-gui`로 부팅했는지 확인합니다.

## 3. 키 값을 버퍼에 저장 (TODO 3)

**목표:** 핸들러에서 데이터 레지스터를 읽고, 누름인 키만 문자로 바꿔 원형 버퍼에 저장합니다.

이미 있는 함수: `is_key_press()`(bit 7로 누름 판별), `get_ascii()`(스캔코드 → 문자), `put_char()`(원형 버퍼에 한 글자 넣기).

**할 일**
1. **TODO 3:** `struct kbd`에 `spinlock_t lock`을 추가하고, `kbd_init()`에서 초기화합니다.
2. **TODO 3:** `i8042_read_data()`에서 `inb()`로 데이터 레지스터를 1바이트 읽습니다.
3. **TODO 3:** 핸들러에서 스캔코드 읽기 → 누름 판별 → 문자 변환 → 정보 출력 → 누름이면 락을 잡고 버퍼에 저장합니다.
   `dev_id`는 `request_irq`에 넘긴 `&devs[0]`이므로 형변환해서 씁니다. 출력 형식은 아래와 같습니다.

```c
pr_info("IRQ %d: scancode=0x%x (%u) pressed=%d ch=%c\n",
	irq_no, scancode, scancode, pressed, ch);
```

```bash
dmesg -C
insmod kbd.ko
# (QEMU 창에서 a, b, c 입력)
dmesg
```

**확인할 것**
- `a` 키를 눌렀다 떼면 어떤 메시지가 두 줄 나오는가? 두 스캔코드는 어떤 관계인가?
- 원래 드라이버도 `0x60`을 읽는데, 우리가 같은 값을 또 읽어도 괜찮은가?
- 핸들러에서는 왜 `spin_lock_irqsave` 대신 `spin_lock`을 써도 되는가?
- 핸들러에서 버퍼를 `kmalloc(GFP_KERNEL)`로 매번 할당하면 어떻게 되는가?

**막히면:** 문자가 엉뚱하게 나오면 `i8042_read_data()`가 상태 레지스터가 아닌 데이터 레지스터(`0x60`)를 읽는지 확인합니다.

**첫 키가 빠질 때:** `insmod` 직후 첫 키가 버퍼에 들어가지 않고, 누름 대신 뗌 스캔코드(예: `h`의 `0xa3`)만 두 번 찍힐 수 있습니다.
우리 핸들러는 i8042 드라이버가 `0x60`을 읽은 **뒤에** 다시 읽는데, 컨트롤러에 다음 바이트가 이미 대기 중이면
i8042가 읽는 순간 데이터 레지스터가 다음 값으로 바뀌기 때문입니다. 원래 드라이버 옆에서 엿보는 설계의 한계이며, 한 번 더 입력하면 정상입니다.
QEMU(TCG) 환경에서는 모듈을 올린 뒤 첫 키에서 주로 나타납니다. 위 "같은 값을 또 읽어도 괜찮은가?" 질문을 생각할 때 이 예외도 함께 따져 봅니다.

## 4. 버퍼 읽기 (TODO 4)

**목표:** `cat /dev/kbd`로 저장된 키를 읽을 수 있게 `read`를 구현합니다.

**할 일**
1. **TODO 4:** `get_char()`에서 버퍼에 글자가 있으면 하나 꺼내고 `count`, `get_idx`를 갱신합니다. 꺼냈으면 참, 비었으면 거짓을 반환합니다.
2. **TODO 4:** `kbd_read()`에서 요청한 크기만큼, 또는 버퍼가 빌 때까지 한 글자씩 꺼내 사용자에게 복사하고 복사한 바이트 수를 반환합니다.
   반복 한 번은 **락(irqsave) 잡기 → `get_char` → 락 풀기 → `put_user`** 순서입니다. `put_user`가 실패하면 `-EFAULT`를 반환합니다.

```bash
insmod kbd.ko
# (QEMU 창에서 h, e, l, l, o 입력)
cat /dev/kbd
cat /dev/kbd
```

**확인할 것**
- 첫 번째 `cat`과 두 번째 `cat`의 출력은 왜 다른가?
- 버퍼가 비었을 때 `kbd_read`가 0을 반환하면 `cat`은 어떻게 되는가?
- `kbd_read`에서 `spin_lock()`만 쓰면 언제 문제가 되는가?
- `put_user`를 락 안에서 호출하면 왜 안 되는가?

## 5. 버퍼 초기화 (TODO 5)

**목표:** 장치에 무엇이든 쓰면 버퍼가 비워지도록 `write`를 추가합니다.

**할 일**
1. **TODO 5:** `reset_buffer()`에서 `count`, `put_idx`, `get_idx`를 0으로 만듭니다.
2. **TODO 5:** `kbd_write()`에서 락(irqsave)을 잡고 `reset_buffer()`를 호출한 뒤, 받은 크기를 그대로 반환합니다.
3. **TODO 5:** `kbd_fops`에 `.write`를 연결합니다.

```bash
# (QEMU 창에서 키 몇 개 입력)
echo "clear" > /dev/kbd
cat /dev/kbd                    # 아무것도 안 나와야 함
# (QEMU 창에서 다시 입력)
cat /dev/kbd                    # 새로 누른 키만 나옴
```

**확인할 것**
- `kbd_write`가 받은 크기 대신 0을 반환하면 `echo`는 어떻게 되는가?
- `reset_buffer`도 락으로 보호해야 하는 이유는?

## 추가 문제: kfifo

직접 만든 원형 버퍼(`buf`, `put_idx`, `get_idx`, `count`)를 커널이 제공하는 `kfifo`로 바꿉니다.
예제는 `linux-5.15.2/samples/kfifo/`에 있습니다. 템플릿에는 정답이 없으므로 `labs/`의 풀이 파일에서 직접 고칩니다.

| API | 하는 일 |
| --- | --- |
| `DECLARE_KFIFO(name, type, size)` / `INIT_KFIFO(name)` | 고정 크기 FIFO 선언과 초기화 (크기는 2의 거듭제곱) |
| `kfifo_put(&fifo, val)` | 하나 넣기 |
| `kfifo_get(&fifo, &val)` | 하나 꺼내기 |
| `kfifo_reset(&fifo)` | 비우기 |

**확인할 것**
- kfifo를 쓰면 스핀락이 필요 없을까? `reset`이나 여러 프로세스의 동시 `read()`가 있을 때는 어떤가?

## 스터디에서 확인할 것

- 장치를 제어한다는 것이 레지스터를 읽고 쓰는 것임을, I/O 포트와 메모리 맵 I/O의 차이와 함께 설명할 수 있습니다.
- 키 하나를 누른 뒤 내 핸들러가 실행되기까지의 과정과, 공유 IRQ에서 `dev_id`·반환값의 의미를 설명할 수 있습니다.
- 인터럽트 컨텍스트에서 하면 안 되는 일과, 핸들러·`read()` 양쪽에서 쓰는 락이 다른 이유를 기록합니다.
