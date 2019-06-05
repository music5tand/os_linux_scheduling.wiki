###### 작성자 : JungyoonHan, 
###### 최초 작성일 : 2019.05.31
###### 최신 수정일 : 2019.06.05

Linux Scheduling
=====
### Linux kernel 2.6
![linux2.6](https://www.cs.montana.edu/~chandrima.sarkar/AdvancedOS/CSCI560_Proj_main/fig1.jpg)
<br>linux scheduler
- 실행큐(Run queue) <br>
![runqueue](https://www.cs.montana.edu/~chandrima.sarkar/AdvancedOS/CSCI560_Proj_main/6.png)<br>
각 프로세서(CPU)에 대해 실행큐가 생성된다. 이는 kernel/sched.c에 struct _runqueue에 정의되어 있다. 각각의 실행큐는 주어진 프로세서에서 실행가능한 프로세스 목록을 포함한다. sched.c, notsched.h에 정의되어있는 struct_runqueue는 스케줄러의 내부 데이터 구조를 추상화한다. 실행큐의 100번째 우선순위까지는 real-time tasks를 위해 예약되어 있으며 마지막 40개는 user tasks에 사용된다. (MAX_RT_PRIO = 100, MAX_PRIO = 140) 활성 실행큐(active runqueue)라 불리는 CPU의 실행큐 이외에도 만료된 큐(expired runqueue)가 있다. active runqueue의 태스크가 모든 time slice를 사용하면 만료된 큐(expired queue)로 이동한다.
- 스케줄 클래스(Schedule Class) <br>
스케줄러 모듈의 확장가능한 계층구조이다. 이 모듈은 스케줄링 정책 세부사항을 캡슐화하고, 핵심코드 없이 스케줄러 코어에서 호출된다. 스케줄링 클래스는 thesched_class 구조체를 통해 구현되며, 흥미로운 이벤트가 발생할 때마다 호출되어야하는 함수에 대한 후크를 포함한다. 태스크 struct task_struct 및 sched_class를 통해 스케줄 정책을 참조한다
- 로드 밸런서(Load balancer) <br>
SMP 환경에서 각 CPU에는 고유한 한 실행큐가 있다. 이러한 큐는 수시로 불균형을 일으킬 수 있다. 빈 태스크가 있는 실행큐는 관련 CPU를 유휴 상태로 만든다. 이는 SMP 시스템을 최대한 활용하지 못하는데, 이 때 load balancer가 이 문제를 해결한다. Load balancer는 시스템이 스케줄링 작업을 요구할 때마다 호출되며, 실행큐의 균형이 맞지 않으면 load balancer는 가장 빈번한 프로세서에서 유휴 프로세서로 유휴 태스크를 끌어내려고 시도한다.

2.6.32에는 두가지 클래스가 구현되어 있다.
1. CFS(Completely Fair Schedule) class (for non real-time) <br>
2. RT(Real Time) schedule class (for real-time) <br>

#### linux kernel 2.6 스케줄링 정책
- SCHED_NORMAL(SCHED_OTHER) <br>
일반적인 작업을 위한 전통적인 time sharing process다.
  * CFS(Completely Fair Schedule)
  * 각 작업에 nice값이 할당된다.
  * PRIO(priority) = MAX_RT_PRIO + nice + 20
  * time slice가 할당된다.
  * 같은 우선순위 PRIO(priority)는 Round Robin으로 수행한다.
  * 우선순위(priority)와 공정성(fairness)를 보장한다.
  * 일반적 사용자 프로세스에 적용된다.
  * I/O bound process
- SCHED_FIFO <br>
First In First Out real-time process
  * RT(Real Time schedule)
  * CPU를 자발적으로 양도 할 때까지 실행한다.(time slice가 할당되지 않는다.)
  * 우선 순위가 더 높은 프로세스가 선점한다.
  * 비선점형(nonpreemptive)이다.
  * Super User만이 생성 가능하다.
  * 고정 우선순위를 사용한다.
- SCHED_RR <br>
Round Robin real-time process
  * RT(Real Time schedule)
  * 우선순위가 동일한 프로세스는 round-robin 시간 공유 방식으로 동작한다.
  * time slice를 할당하고 time slice가 모두 소모될 때까지 실행한다.
  * 주어진 priority 레벨의 모든 RR(Round Robin)작업이 time slice를 소모하면, time slice가 다시 채워지고 계속 실행한다.
  * priority level을 유지한다.
  * Super User만이 생성 가능하다.
  * 고정 우선순위를 사용한다.
- SCHED_BATCH <br>
process의 batch 스타일 실행
  * CFS(Completely Fair Schedule)
  * 자주 깨어나는 태스크를 덜 자주 스케줄링 되로록 유도한다.
  * SCHED_OTHER와 유사하다.
  * ~For computing-intensive tasks (??)~
  * time slice는 길고, process는 Round Robin으로 실행된다.
  * 우선순위가 가장 낮은 태스크를 일괄(batch)처리한다.(nice = +19)
- SCHED_IDLE <br>
우선순위가 낮은 백그라운드 작업을 실행
  * CFS(Completely Fair Schedule)
  * SCHED_OTHER와 유사하다.
  * nice 값은 이 정책에 영향을 미치지 않는다.
  * 우선순위가 매우 낮다.(nice 값이 +19보다 낮다.)


<strong>프로세스 스케줄링 정책과 우선순위 수정</strong><br>
procpri/sched_set.c
~~~
#include <sched.h>
#include "tlpi_hdr.h"
int main(int argc, char *argv[]){
    int j, pol;
    struct sched_param sp;
    if (argc < 3 || strchr("rfo", argc[1][0]) == NULL)
        usageErr("%s policy priority [pid...]\n"
                "   policy is 'r' (RR), 'f' (FIFO), "
#ifdef SCHED_BATCH
                "'b' (BATCH), "
#endif
#ifdef SCHED_IDLE
                "'i' (IDLE), "
#endif
                "or 'o' (OTHER)\n",
                argv[0]);
    pol = (argv[1][0] == 'r') ? SCHED_RR :
                (argv[1][0] == 'f') ? SCHED_FIFO :
#ifdef SCHED_BATCH
                (argv[1][0] == 'b') ? SCHED_BATCH :
#endif
#ifdef SCHED_IDLE
                (argv[1][0] == 'i') ? SCHED_IDLE :
#endif
                SCHED_OTHER;
    sp.sched_priority = getInt(argv[2], 0, "priority");

    for(j = 3; j < argc; j++)
        if (sched_setscheduler(getLong(argv[j], 0, "pid"), pol, &sp) == -1)
            errExit("sched_getscheduler");
    exit(EXIT_SUCCESS);
}
~~~
함수 해설
~~~
sched_scheduler()
~~~
> process ID가 pid에 명시된 프로세스의 스케줄링 정책과 우선순위를 모두 변경한다.<br>
pid = 0이면, 호출 프로세스 속성이 변경된다.
~~~
#include <sched.h>
int sched_setscheduler(pid_t pid, int policy, const struct sched_param *param);
~~~

> 성공하면 0을 리턴하고, 에러가 발생하면 -1을 리턴한다.<br>
sched_setscheduler() 호출이 성공하면 pid에 명시된 프로세스를 해당 우선순위 레벨 큐의 마지막으로 이동한다.<br>
param 인자 구조체는 다음과 같다.
~~~
struct sched_param{
    int sched_priority /*스케줄링 우선순위*/
};
~~~
sched_priority : SCHED_RR, SCHED_FIFO 정책의 경우, sched_get_priority_min()과 sched_get_priority_max()가 가리키는 범위의 값이어야 한다.
~~~
#include <sched.h>
int sched_setparam(pid_t pid, const struct sched_param *param);
~~~
> 성공하면 0을 리턴하고, 에러가 발생하면 -1을 리턴한다.<br>
sched_setparam() 호출이 성공하면 pid에 명시된 프로세스를 해당 우선순위 레벨 큐의 마지막으로 이동한다.

<strong>프로세스 스케줄링 정책과 우선순위 추출</strong><br>
procpri/sched_view.c
~~~
#include <sched.h>
#include "tipi_hdr.h"
int main(int argc, char *argv[]){
    int j, pol;
    struct sched_param sp;

    for(j = 1; j < argc; j++){
        pol = sched_getscheduler(getLong(argv[j], 0, "pid"));
        if(pol == -1)
            errExit("sched_getscheduler");
        if(sched_getparam(getLong(argv[j], 0, "pid"), &sp) == -1)
            errExit("sched_getparam");
        printf("%s: %-5s %2d\n", argv[j],
                (pol == SCHED_OTHER) ? "OTHER" :
                (pol == SCHED_RR) ? "RR" :
                (pol == SCHED_FIFO) ? "FIFO" :
#ifdef SCHED_BATCH      /* 리눅스 고유 */
                (pol == SCHED_BATCH) ? "BATCH" :
#endif
#ifdef SCHED_IDLE       /* 리눅스 고유 */
                (pol == SCHED_IDLE) ? "IDLE" :
#endif
                "???", sp.sched_priority);
    }
    exit(EXIT_SUCCESS);
}
~~~
함수해설
~~~
* 아래 두 함수의 시스템 호출은 프로세스의 스케줄링 정책과 우선순위를 추출한다.
#include <sched.h>
int sched_getscheduler(pid_t, pid);
~~~
> 스케줄링 정책을 리턴한다. 에러가 발생하면 -1을 리턴한다.
~~~
#include <sched.h>
int sched_getparam(pid_t pid, struct sched_param *param);
~~~
> 성공하면 0을 리턴하고, 에러가 발생하면 -1을 리턴한다.

<strong>CPU 소유권 포기</strong>
~~~
#include <sched.h>
int sched_yield(void);
~~~
> 성공하면 0을 리턴하고, 에러가 발생하면 -1을 리턴한다.<br>커널에 재스케줄링을 요구하여 호출프로세스는 가장 뒤로 옮겨진다.<br>한 번의 조건 테스트로 기다리는 조건이 만족하지 않을 때, 다른 프로세스에 스케줄을 양보한다.

#### For real-time scheduling
[kernel/sched_rt.c (version2.6.32)](https://elixir.bootlin.com/linux/v2.6.32/source/kernel/sched_rt.c)에 구현되어 있다.<br>
POSIX 표준에 정의된 real-time mechanism을 따른다.<br>
Linux의 real-time scheduling은 soft real-time scheduling이다.
* soft real-time scheduling <br>
작업실행에 대한 시간 제약이 있지만, 이를 지키지 못하더라도 전체 시스템에 큰 영향을 끼치지 않는 시스템이다. 실시간 프로세스의 상대적인 우선순위에 대해서는 엄격하나, 일단 프로세스가 실행가능하게 된 후, 그 실시간 프로세스가 얼마나 빨리 스케줄 될 지에 대해서는 보장을 하지 않는다.

1. <strong>FCFS Scheduling (First Come First Served, 선입 선처리)</strong> <br>
준비 queue에 먼저 도착한 프로세스에게 먼저 CPU를 할당해주며, CPU를 할당받은 프로세스는 스스로 CPU를 반납할 때까지 CPU를 독점하는 비선점(nonpreemptive)방식이다. 이는 평균 응답시간이 길어진다는 단점이 있어서 대화식 시스템(interactive system)에 적합하지 않다.
2. <strong> Round-Robin Scheduling</strong> <br>
시분할 시스템(time-sharing system)을 위해 설계된 선점형(preemptive) 스케줄링으로, 프로세스들 사이에 우선순위를 두지 않고 순서대로 시간단위(time quantum)로 CPU를 할당하는 방식이다. 즉, 우선순위가 같을 때 실행된다. 타임 슬라이스(time slice)가 다 소진되었을 때 스케줄링 queue의 맨 마지막으로 삽입되어 같은 우선순위의 모든 다른 프로세서의 스케줄링 이후에 CPU를 받게 한다. 문맥 전환(context switch)의 오버헤드(overhead)가 큰 반면, 응답시간이 짧아진다는 장점이 있다.<br>
#### 2.4와 2.6의 실행시간 비교
1 CPU
![CPU1](https://www.cs.montana.edu/~chandrima.sarkar/AdvancedOS/CSCI560_Proj_main/2.png)<br>
2 CPU
![CPU2](https://www.cs.montana.edu/~chandrima.sarkar/AdvancedOS/CSCI560_Proj_main/3.png)

---------
### 요약
linux kernel version 2.6 real-time scheduling
* 2.6의 스케줄링 정책에는 real-time scheduling을 위한 선점형인 SCHED_FIFO, 비선점형인 SCHED_RR와, non real-time scheduling(CFS(Completely Fair Scheduling))을 위한 일반적인 사용자 프로세스에 적용되는 SCHED_OTHER, 프로세스의 batch style을 실행하는 SCHED_BATCH, 우선순위가 낮은 태스크를 실행하는 SCHED_IDLE이 있다. 2.4와는 달리 2.6에는 SCHED_OTHER와 유사한 SCHED_BATCH, SCHED_IDLE이 추가되었다. real-time scheduling은 선입선처리(FCFS(First Come First Served))방식과 우선순위가 같을 때 실행하는 라운드 로빈(Round Robin) 스케줄링 방식을 사용한다.


###### 출처
###### Operating System Concepts - Abraham Silberschatz
###### 기초 리눅스 API vol.1 - 마이클 커리크스
###### [Scheduling in Linux](https://www.cs.montana.edu/~chandrima.sarkar/AdvancedOS/CSCI560_Proj_main/index.html#D)
###### [real-time computing](https://ko.wikipedia.org/wiki/%EC%8B%A4%EC%8B%9C%EA%B0%84_%EC%BB%B4%ED%93%A8%ED%8C%85)
###### [Round-Robin Scheduling](https://ko.wikipedia.org/wiki/%EB%9D%BC%EC%9A%B4%EB%93%9C_%EB%A1%9C%EB%B9%88_%EC%8A%A4%EC%BC%80%EC%A4%84%EB%A7%81)