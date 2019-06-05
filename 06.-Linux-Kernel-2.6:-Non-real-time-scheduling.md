
###### 작성자 : hyeonsujeong
###### 최초 작성일 : 2091.06.02
###### 최신 수정일 : 2019.06.05
------------------------------
# LINUX kernel 2.6
## 2.4 버전과의 차이
LINUX 2.6은 선점형(preemption points in the kernel)이라는 특징을 갖게 되었다. 그러나 완전한 RTOS 성능을 갖는 것은 아니다. POSIX 표준을 사용하여 좀 더 향상된 thread, signal, timer 기능을 지원하는 것 또한 특징이다. 또한, 스케줄러의 알고리즘을 단순화해 스케줄링 성능을 향상시켰다. 이전 버전의 경우 다음에 수행할 프로세스를 결정하는 스케줄러의 동작이 복잡했다

## non-real-time scheduling
리눅스 스케줄러는 각 클래스 별로 특정 우선순위를 부여받는 스케줄링 클래스에 기반한다. 스케줄링 기준은 리눅스 운영 이동장치 위한 기준과 동일하지 않다. 스케줄러는 높은 우선순위 클래스에 속한 가장 높은 우선순위의 태스크를 선택한다.
표준 리눅스 커널은 디폴트 스케줄링 클래스와 실시간 스케줄링 클래스라는 두 스케줄링 클래스를 구현한다. 그 중 디폴트 스케줄링 클래스는 CFS(Completely Fair Scheduler) 스케줄링 알고리즘을 사용한다. 리눅스 커널 버전이 2.6에 들어서며 완전 공평 스케줄러(CFS, Completely Fair Scheduler)를 선도하게 되었으며, 2.6.23 버전부터 CFS(Completely Fair Scheduler, 완벽한 공평 스케줄러)가 디폴트 스케줄링 알고리즘이 되었다. CFS는 현재도 기본 스케줄러로 사용되고 있다. 

## CFS(Completely Fair Scheduler)
CFS는 공정하고 선점할 수 있는 방식의 사분할 알고리즘이다. 프로세스 실행을 위해 CPU 자원 할당을 관리, 상호작용 성능을 극대화하면서도 전반적 자원 이용을 극대화하는 것을 목표로 한다.

### 전통적 UNIX 프로세스 스케줄러와의 차이
 공평한 스케줄링(fair scheduling)으로 전환함으로써 CFS는 전통적 UNIX 프로세스 스케줄링과는 여러 면에서 차이를 가지게 된다. 그 결과 전통적 UNIX프로세스 스케줄러와 크게 달라진다. 핵심적인 이유는 **런큐**-정통적 의미의 타임슬라이스(timeslice)-**를 없앴기 때문이다.**
 전통적 UNIX 스케줄러는 프로세스에 고정된 타임슬라이스를 부여한다. 타임슬라이스란 처리기의 슬라이스 즉 프로세스에 주어진 시간의 길이를 나타낸다. 높거나 낮은 우선순위를 가지는 프로세스에 대해서는 값을 늘이거나 줄인다. 이에 따라 한 프로세스는 자신의 시간 슬라이스 길이만큼 수행되고 높은 우선순위 프로세스가 낮은 우선순위 프로세스 보다 먼저 수행되었다. 이는 단순한 알고리듬으로, 초기의 시분할 시스템에는 잘 동작했지만 현대의 데스크톱과 휴대 장치에서는 좋은 대화형 성능, 공평함을 제공하지 못함이 증명되었다.
 이러한 접근은 우선순위 기반의 선점가능 스케줄링 알고리즘에서 우선순위를 타임 슬라이스로 맵 할 때의 문제점들을 해결해 준다. 이 문제는 고전적인 UNIX로도 해결할 수 있다. 그러나 해결하기 위한 동작이 복잡했다. 하지만 CFS는 이 문제를 단순한 알고리즘으로 해결한다, 서버에서 처리량 성능을 훼손하지 않으면서 휴대 장치와 같은 대화형 작업 부하에 좋은 성능을 발휘할 수 있도록 한다.

### 작동 방식
#### CFS는 정적 슬라이스 개념을 없앴다.
 이 대신 모든 각각의 프로세스는 처리기 시간의 비율을 할당 받는다, 할당의 실제 길이는 수행가능 프로세스의 수에 의해 좌우된다. 상대 우선순위에 상응하는 시간 할당량의 길이가 정해지는 경직된 규칙(정통적 의미의 타임 슬라이스)을 사용하지 않고 각 태스크에게 CPU 처리시간의 비율을 할당한다. N개의 수행 가능한 프로세스가 있다면 CFS는 각각 1/N의 시간을 받을 수 있다고 가정하고, 각 프로세스 할당 시간의 무게는 각 태스크에게 할당된 nice값에 기반 두고 계산된다. nice란 값이 증가되면 자신의 상대적 우선순위를 낮추게 되어, 다른 태스크들에게 잘 해 준다는 의미를 갖고 있다. nice값은 -20 ~ 19 중 정해지며 default value는 0이다. 값이 적을수록 더 큰 비율의 CPU 처리시간을 할당 받아 우선순위가 높아진다. 시스템의 다른 부분에 대해서는 nice하지 않아진다. 보통 태스크들은 nice값 기반으로 100~139의 우선순위를 할당 받는다.

#### 코드 해설
##### sched_slice()
    `/*
     We calculate the wall-time slice from the period by taking a part
     proportional to the weight.
     s = p*P[w/rw]
     */
    static u64 sched_slice(struct cfs_rq *cfs_rq, struct sched_entity *se)
    {
        u64 slice = __sched_period(cfs_rq->nr_running + !se->on_rq);

        for_each_sched_entity(se) {
                struct load_weight *load;
                struct load_weight lw;

                cfs_rq = cfs_rq_of(se);
                load = &cfs_rq->load;

                if (unlikely(!se->on_rq)) {
                        lw = cfs_rq->load;

                        update_load_add(&lw, se->load.weight);
                        load = &lw;
                }
                slice = __calc_delta(slice, se->load.weight, load);
        }
        return slice;
    }
최상위 스케줄 엔티티의 루트까지 연결된 경우 루프를 돌며 스케줄 엔티티 cfs 런큐의 load에 스케줄 엔티티 로드를 추가한다.

* 코드 라인 9에서 cfs 런큐에서 동작 중인 태스크들 + 1(스케줄 엔티티가 런큐에 있지 않은 경우에 한하여)의 개수로 스케줄링 latency를 구해 slice에 대입한다.
* 코드 라인 11에서 스케줄 엔티티의 루트까지 루프를 돈다.
태스크 그룹을 사용한 계층 구조인 경우 루트 태스크 그룹까지 로드를 갱신한다.
* 코드 라인 15~16에서 요청한 스케줄 엔티티가 사용하는 cfs 런큐에서 load 값을 임시 변수 lw에 대입한다.
* 코드 라인 18~23에서 낮은 확률로 요청한 엔티티가 아직 런큐에 없는 경우 이 스케줄링 엔티티의 load.weight 값을 임시 변수 lw를 가리키는 load에 cfs 런큐의 로드에 추가한다.
* 코드 라인 24에서 이 엔티티에 대한 time slice를 구해온다.
* 코드 라인 26에서 최종 slice 값을 반환한다.

출처: http://jake.dothome.co.kr/cfs/

#### CFS는 우선순위를 직접 할당하지 않는다.
 그보다 각 태스크별로 vruntime이라는 변수에 태스크가 실행된 시간을 기록하여 가상 실행 시간을 유지한다. 이 가상 실행 시간은 태스크의 우선순위에 기반한 감쇠 지수(decay factor)와 관련된다. 낮은 우선순위 태스크는 높은 우선순위 태스크보다 감쇠율이 높다. nice값이 0인 보통 우선순위의 태스크의 경우 가상 실행 시간은 실제 물리적 실행 시간과 같다.
한 프로세스의 실제 수행시간을 계산하기 위해서는 목표 지연(targeted latency)이라는 설정 가능한 변수를 사용한다. 목표 지연, 즉 목적 지연시간은 모든 수행 가능한 태스크가 적어도 한 번씩은 실행될 수 있도록 하는 시간 간격이다. 디폴트값과 최소값을 가지며 시스템 상에 활성 태스크의 개수가 임계치보다 많아지면 증가한다. 실제 수행시간 계산 시에는 이산 값을 가지는 시간 할당량을 사용하지 않고 목적 지연시간을 찾는다. CPU 시간의 비율은 목적 지연시간의 값으로부터 할당된다.

#### vruntime 산출 코드 해설
##### sched_vslice()
    /*
     * We calculate the vruntime slice of a to-be-inserted task.
     *
     * vs = s/w
     */
    static u64 sched_vslice(struct cfs_rq *cfs_rq, struct sched_entity *se)
    {
            return calc_delta_fair(sched_slice(cfs_rq, se), se);
    }
스케줄 엔티티의 로드에 해당하는 time slice 값을 산출하고 이를 통해 vruntime 을 구한다.

* sched_slice() 함수를 통해 스케줄 엔티티의 로드에 해당하는 기간인 time slice를 구한다.
    * 예) rpi2: 스케줄 기간 18ms에서 6개의 태스크 중 현재 태스크가 로드 weight으로 기여한 시간이 3ms라고 할 때
* 그런 후 calc_delta_fair() 함수를 통해 스케줄 엔티티의 로드 weight과 반비례한 time slice 값을 반환한다.
    * 예) 2개의 태스크에 대해 각각 1024, 3072의 로드 weight이 주어졌을 때
        * 6ms의 스케줄 주기를 사용한 경우 각각의 로드 weight에 따라  1.5ms와 4.5ms의 time slice를 할당받는다.
        * 이 기간으로 calc_delta_fair() 함수를 통한 경우 각각 ‘1.5ms * (1024/1024)’ , ‘4.5ms * (1024/3072)=1.5ms’ 수식으로 동일하게 1.5ms의 시간이 산출된다.
        * 산출된 이 값을 기존 vruntime에 누적하여 사용한다.
출처: http://jake.dothome.co.kr/cfs/


##### calc_delta_fair()
    /*
     * delta /= w
     */
    static inline u64 calc_delta_fair(u64 delta, struct sched_entity *se)
    {
            if (unlikely(se->load.weight != NICE_0_LOAD))
                    delta = __calc_delta(delta, NICE_0_LOAD, &se->load);
    
            return delta;
    }
time slice 값에 해당하는 vruntime 값을 산출한다.
* vruntime = time slice * wieght-0 / weight
출처: http://jake.dothome.co.kr/cfs/


#### 최소 입도(minimum granularity)를 사용한다.
다만 프로세스가 과도하게 많아지면 목표 지연에 의해 프로세스가 너무 짧은 시간 수행되어 비효율이 발생한다. 이를 해결하기 위해 CFS에 최소 입도(minimum granularity)라는 두 번째 설정 가능 변수가 등장했다. 최소 입도는 임의의 프로세스가 받는 최소의 시간 할당량이다. 모든 프로세스는 목표 지연에 관계없이 최소한 최소 입도만큼은 수행되어야 한다. 이를 통해 수행가능 프로세스가 지나치게 많아질 경우 스위칭 비용이 수용하기 어려울 정도로 커지는 것을 방지하고, 공평성을 유지하려는 시도를 위반한다. 그러나 통상적인 경우에는 수행가능 프로세스의 수가 합리적으로 유지되고 공평성과 스위칭 비용이 최대화된다.

#### 리눅스 CFS 스케줄러에서 모든 실행 가능한 태스크는 키 값이 vruntime인 균형이진 탐색트리인 적-백 트리의 형태로 관리된다.
 태스크가 실행 가능해지면 트리에 추가되고, 실행 불가능해지면 트리에서 제거된다. 처리시간이 적게 주어질수록(=키값이 작을수록, CPU 스케줄러의 우선순위가 높을수록) 트리의 왼편에 위치하게 된다. 적-백 트리는 균형 트리이기 때문에 가장 왼쪽노드를 찾기 위해서 O(lgN) 연산(N=트리의 노드 개수)이 필요하다. 그러나 리눅스 스케줄러는 효율을 위해 이 값을 rb_leftmost 변수에 캐싱한다. 따라서 다음 실행할 태스크를 결정하려면 rb_leftmost 캐시값을 보면 된다.
 입출력 중심의 태스크 하나, CPU 중심의 태스크 하나가 같은 nice값 가질 경우(우선순위가 같을 경우) 입출력 중심 태스크의 vruntime값이 CPU 중심 태스크의 vruntime값보다 크다. 보통 입출력 중심 태스크는 추가 입출력을 위하여 짧은 시간 실행, 봉쇄되지만 CPU 중심 태스크는 실행될 기회를 얻을 때마다 시간 주기를 전부 소진하려 하기 때문이다. 태스크가 기다리던 입출력이 완료되는 등 입출력 중심 태스크가 실행 가능해지면 현재 실행중인 CPU 중심 태스크를 선점하게 된다.

# 요약
## CFS(Completely Fair Scheduler)
* 공정하고 선점할 수 있는 방식의 시분할 알고리즘
* 정적 슬라이스를 없애고 NICE값을 통해 우선순위 할당.
* 키 값이 vruntime인 적백트리의 형태로 관리
* 목표 지연(targetd latency)를 통해 모든 태스크가 한 번씩 실행될 수 있도록 함
* 최소 입도(minimum granularity)를 통해 목표 지연에 의한 비효율 방지

## 출처
* 운영체제 9판. Silberschatz
* http://jake.dothome.co.kr/cfs/