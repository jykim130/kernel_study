# Lab 05. 지연 작업 (Deferred Work)

Lab 04의 인터럽트 핸들러는 "짧게 끝내고, 잠들면 안 된다"는 규칙이 있었습니다.
이번 Lab에서는 그 규칙 때문에 핸들러에서 못 하는 일을 **나중에, 다른 문맥에서** 실행하는 방법을 다룹니다.
커널 타이머(`timer_list`)로 일을 정해진 시간 뒤에 실행하고, 타이머 안에서 잠들면 어떻게 되는지 확인한 뒤,
같은 일을 workqueue(`work_struct`)로 옮겨 잠들 수 있는 커널 스레드(kworker)에서 실행합니다.

- 원문: [UPB SO2 Lab 06 - Deferred work](https://linux-kernel-labs.github.io/refs/heads/master/labs/deferred_work.html)
- 원본 출처: [linux-kernel-labs/linux](https://github.com/linux-kernel-labs/linux) `a251a60`의 `tools/labs/templates/deferred_work` (GPL-2.0)
- 원본은 Linux 5.10.14 기준이고, 이 실습 환경은 Linux 5.15.2입니다. 5.15에서 컴파일되도록 고친 곳은 [UPSTREAM.md](../../UPSTREAM.md)에 적었습니다.
- 이 디렉토리(`templates/lab05-deferred-work/`)의 소스에는 **정답이 들어 있습니다.** 풀이는 `make skels`로 만든 `labs/lab05-deferred-work/`에서 합니다.

## 이번 Lab의 구성

| 문제 | 파일 | TODO | 내용 |
| --- | --- | --- | --- |
| 1 | `1-2-timer/timer.c` | 1, 2 | 1초마다 메시지를 찍는 타이머 |
| 2 | `3-4-5-deferred/kernel/deferred.c` | 1, 2 | ioctl로 타이머를 걸고 취소하기, 타이머 안에서 잠들어 보기 |
| 3 | `3-4-5-deferred/kernel/deferred.c` | 3 | 잠드는 일을 workqueue로 옮기기 |
| 추가 A | `3-4-5-deferred/kernel/deferred.c` | 4 | 타이머로 프로세스가 끝났는지 감시하기 |
| 추가 B | `6-kthread/kthread.c` | 전부 | 커널 스레드를 직접 만들고 끝내기 |

```txt
lab05-deferred-work/
├── Makefile                 labs/ 안에서 make로 모듈만 빌드할 때 사용
├── Kbuild                   세 모듈(timer, deferred, kthread)을 한 번에 빌드하도록 나열
├── 1-2-timer/timer.c        문제 1
├── 3-4-5-deferred/
│   ├── include/deferred.h   ioctl 명령 번호 (모듈과 테스트 프로그램이 함께 씀)
│   ├── kernel/deferred.c    문제 2, 3, 추가 A
│   ├── kernel/makenode      /dev/deferred를 만드는 스크립트
│   └── user/test.c          ioctl을 보내는 테스트 프로그램 (완성본, 고칠 필요 없음)
└── 6-kthread/kthread.c      추가 B
```

## 준비

빌드 명령은 Ubuntu VM의 `kernel-utils/`에서 실행합니다.

```bash
make skels LAB=lab05-deferred-work                    # 처음 한 번: 스켈레톤 생성
make -C labs/lab05-deferred-work/3-4-5-deferred/user  # 테스트 프로그램 빌드 (게스트에 gcc가 없음)
make lab LAB=lab05-deferred-work                      # 세 모듈 빌드 + 게스트로 보낼 준비
make update-image
make boot
```

TODO는 파일마다 누적됩니다. 중간 문제부터 하려면 `TODO=n`을 씁니다. 예를 들어 `TODO=3`이면 TODO 1~2가 채워진 상태로 생성됩니다.
이미 있는 파일은 덮어쓰지 않으므로, 다시 만들려면 해당 파일을 먼저 옮겨 둡니다.

게스트(`root` / `kernel`)에서는 major 42를 쓰는 이전 Lab 모듈을 내리고 장치 파일을 만듭니다. `/dev`는 부팅할 때마다 새로 만들어집니다.

```bash
lsmod | grep -E "so2_cdev|kbd" && rmmod so2_cdev kbd 2>/dev/null
cd /root/labs/lab05-deferred-work
sh 3-4-5-deferred/kernel/makenode        # /dev/deferred (c 42 0)
```

## 코드 먼저 읽기

이번 Lab의 API가 커널 안에서 어떻게 불리는지는 아래와 같습니다. 노션 가이드의 그림과 함께 보세요.

**타이머가 실행되기까지 (`kernel/time/timer.c`)**

```txt
타이머 인터럽트 (매 tick, HZ=250이면 4ms마다)
 └ update_process_times() → run_local_timers() → raise_softirq(TIMER_SOFTIRQ)
인터럽트에서 돌아가는 길 (irq_exit)
 └ __do_softirq() → run_timer_softirq() → __run_timers()
      └ expires <= jiffies 인 타이머마다 expire_timers() → call_timer_fn() → 내 timer_handler()
```

| API | 하는 일 |
| --- | --- |
| `timer_setup(&t, fn, 0)` | 타이머가 만료되면 부를 함수를 정함. 아직 시작하지 않음 |
| `mod_timer(&t, jiffies + n)` | n tick 뒤에 만료되도록 걸기. 이미 걸려 있으면 시간만 바꿈 |
| `del_timer(&t)` | 걸어 둔 타이머를 취소 |
| `del_timer_sync(&t)` | 취소하고, 다른 CPU에서 핸들러가 실행 중이면 끝날 때까지 기다림. 모듈 exit에서 씀 |
| `from_timer(p, t, field)` | 핸들러가 받은 `timer_list` 주소로 그것을 품은 구조체 주소를 구함 (`container_of`) |

**workqueue가 실행되기까지 (`kernel/workqueue.c`)**

```txt
schedule_work(&w)  → queue_work(system_wq, &w) → __queue_work() → insert_work()  (목록에 넣고 kworker를 깨움)
kworker/N:M 스레드 → worker_thread() → process_one_work() → w->func(w)            (= 내 work_handler)
```

| API | 하는 일 |
| --- | --- |
| `INIT_WORK(&w, fn)` | work가 실행할 함수를 정함 |
| `schedule_work(&w)` | 시스템 workqueue에 넣음. 이미 들어 있으면 다시 넣지 않음 |
| `flush_scheduled_work()` | 시스템 workqueue에 들어 있는 work가 모두 끝날 때까지 기다림 |

**`deferred.c`의 흐름**

```txt
user/test s 3  → ioctl(MY_IOCTL_TIMER_SET, 3)   → flag = SET,   mod_timer(3초 뒤)
user/test a 3  → ioctl(MY_IOCTL_TIMER_ALLOC, 3) → flag = ALLOC, mod_timer(3초 뒤)
user/test c    → ioctl(MY_IOCTL_TIMER_CANCEL)   → del_timer
3초 뒤 timer_handler(): flag가 SET이면 메시지만, ALLOC이면 alloc_io() (5초 잠드는 함수)
```

## 1. 1초마다 실행되는 타이머 (`1-2-timer`, TODO 1, 2)

**할 일**
1. **TODO 1:** `timer_init()`에서 타이머를 `timer_handler`로 설정하고 `TIMER_TIMEOUT`초 뒤로 겁니다. `timer_exit()`에서 확실히 멈춥니다. 핸들러에서는 메시지를 한 번 찍습니다.
2. **TODO 2:** 핸들러가 끝나기 전에 같은 타이머를 다시 `TIMER_TIMEOUT`초 뒤로 겁니다. 지난 시간을 `nseconds`에 더해 찍습니다.

```bash
insmod 1-2-timer/timer.ko
sleep 5; dmesg | tail        # [timer_handler] nseconds = 1, 2, 3 ...
rmmod timer
```

**확인할 것**
- TODO 1만 했을 때 메시지는 몇 번 나오는가? 타이머는 한 번 만료되면 어떻게 되는가?
- `jiffies + TIMER_TIMEOUT * HZ`는 왜 "지금부터 1초 뒤"인가? 이 커널의 HZ는 얼마인가? (`grep 'CONFIG_HZ=' linux-5.15.2/.config`)
- exit에서 `del_timer()` 대신 `del_timer_sync()`를 쓰는 이유는?

## 2. ioctl로 타이머 걸기, 타이머 안에서 잠들기 (`deferred.c`, TODO 1, 2)

**할 일**
1. **TODO 1:** `struct my_device_data`에 `timer_list`를 넣고, init에서 설정, exit에서 멈춥니다.
   ioctl `MY_IOCTL_TIMER_SET`은 `arg`초 뒤로 타이머를 걸고, `MY_IOCTL_TIMER_CANCEL`은 취소합니다.
   핸들러는 `from_timer()`로 장치 구조체를 얻고, `current`의 pid와 이름을 찍습니다.
2. **TODO 2:** `flag`를 추가합니다. SET이면 메시지만 찍고, `MY_IOCTL_TIMER_ALLOC`으로 걸린 타이머(ALLOC)면 `alloc_io()`를 부릅니다.
   `ALLOC_IO_DIRECT`가 정의되어 있으므로 지금은 핸들러 안에서 바로 부릅니다.

```bash
insmod 3-4-5-deferred/kernel/deferred.ko
3-4-5-deferred/user/test s 3 ; sleep 4 ; dmesg | tail -3
3-4-5-deferred/user/test s 10 ; 3-4-5-deferred/user/test c ; sleep 11 ; dmesg | tail -3
3-4-5-deferred/user/test a 3 ; sleep 4 ; dmesg | tail -30     # 타이머 안에서 5초 잠들기
```

마지막 명령은 커널 로그에 `BUG: scheduling while atomic`을 남기고 게스트가 불안정해질 수 있습니다. 로그를 확인한 뒤 `Ctrl-a x`로 QEMU를 끄고 다시 부팅합니다.

**확인할 것**
- 핸들러가 찍은 `pid`와 `comm`은 무엇인가? `test`를 실행한 셸과 관계가 있는가?
- 취소한 타이머는 핸들러가 불리는가?
- `alloc_io()`를 핸들러에서 바로 부르면 어떤 메시지가 나오는가? 왜 잠들 수 없는가?

## 3. 잠드는 일을 workqueue로 옮기기 (`deferred.c`, TODO 3)

**할 일**
1. **TODO 3:** `struct my_device_data`에 `work_struct`를 넣고 init에서 `work_handler`로 설정합니다.
2. **TODO 3:** `work_handler()`에서 `current`를 찍고 `alloc_io()`를 부릅니다. `#undef ALLOC_IO_DIRECT`로 바꾸고, 핸들러의 ALLOC 경우에는 work를 예약만 합니다.
3. **TODO 3:** exit에서 남은 work가 끝날 때까지 기다립니다.

```bash
insmod 3-4-5-deferred/kernel/deferred.ko
3-4-5-deferred/user/test a 2 ; sleep 8 ; dmesg | tail -5
```

**확인할 것**
- `[timer_handler]`와 `[work_handler]`가 찍은 `comm`은 각각 무엇인가?
- `Yawn!`은 타이머가 만료되고 몇 초 뒤에 찍히는가? 그동안 셸은 멈췄는가?
- 5초가 지나기 전에 `rmmod deferred`를 하면 exit는 언제 끝나는가? exit에서 기다리지 않으면 어떻게 될까?

## 추가 A. 프로세스 감시 (TODO 4)

`MY_IOCTL_TIMER_MON`으로 받은 PID의 `task_struct`를 목록에 넣고, 타이머가 1초마다 목록을 돌며 끝난 프로세스를 찾아 알립니다.
목록은 ioctl(프로세스 문맥)과 타이머(softirq)가 함께 쓰므로 스핀락으로 보호합니다.

```bash
sleep 5 &
3-4-5-deferred/user/test p $!
sleep 6 ; dmesg | tail -3      # task sleep (PID) is dead
```

**확인할 것**
- ioctl 쪽은 `spin_lock_bh()`, 타이머 쪽은 `spin_lock()`을 쓰는 이유는? Lab 04의 `spin_lock_irqsave()`와 무엇이 같은가?
- `get_task_struct()` / `put_task_struct()`를 빼면 어떤 문제가 생기는가?

## 추가 B. 커널 스레드 (`6-kthread`)

`kthread_run()`으로 커널 스레드를 만들고, 스레드는 대기 큐에서 잠들어 있다가 `rmmod` 때 깨어나 끝납니다.

```bash
insmod 6-kthread/kthread.ko
ps -eo pid,ppid,stat,args | grep -E "kthreadd|mykthread"
rmmod kthread ; dmesg | tail -4
```

**확인할 것**
- `mykthread0`의 PPID는 무엇인가? 이름이 대괄호로 보이는 이유는?
- 스레드가 잠든 동안 `ps`의 STAT은 무엇인가?

## 스터디에서 확인할 것

- 타이머 인터럽트 → softirq → 내 타이머 핸들러로 이어지는 경로와, 그 핸들러에서 `current`가 의미 없는 이유를 설명할 수 있습니다.
- 타이머·softirq에서 잠들면 안 되는 이유와, workqueue가 그 일을 kworker 스레드로 넘겨 해결하는 방식을 설명할 수 있습니다.
- 모듈을 내릴 때 타이머와 work를 정리하지 않으면 무엇이 남는지 기록합니다.
