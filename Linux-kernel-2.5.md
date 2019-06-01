# Kernel version 2.5

리눅스 커널 2.5 버전의 스케줄링 알고리즘은 이전의 전통적인 유닉스 스케줄링 방식의 문제점, 특히 처리해야할 task의 증가에 잘 대응하지 못하는 점을 개선하여 task의 갯수와 상관없이 상수값 O(1)으로 실행되는 스케줄링 알고리즘이다.

## 스케줄링 정책(Scheduling Policy)

2.5버전의 리눅스 스케줄러는 선점형 우선순위 알고리즘의 형태를 하고 있다. 모든 task는 0에서부터 140사이의 순위(priority)를 할당받으며 real-time task가 0부터 99의 순위를, 그 외의 default task 는 100부터 140사이의 우선순위(nice값) 를 할당받는다.

### Run Queue

모든 처리장치는 각각 자기의 run queue를 보유하고 있으며 이를 이용해 task를 독립적으로 스케줄링 한다. 각 run queue는 active 배열과 expired 배열이 존재하며 active 배열에는 스케줄러를 통해 time quantum이 정해진 task들이 들어가게 된다. 처리장치는 active 배열 안의 task를 priority에 따라 선택하여 처리하며 할당받은 cpu-time을 모두 소모한 task들은 expired 배열로 옮겨지게된다. 위의 과정이 반복되고 activer 배열에 남아있는 task가 없다면 active 배열은 expired 배열로, expired 배열은 active 배열로 바뀌어 처리장치에 의해 다시 실행된다.

### Priority

2.5 버전의 스케줄러는 real-time task과 default task에 서로 다른 priority 할당방식을 채택하고있다. real-time의 경우 이미 우선순위가 정해져 있는 정적우선순위 방식, 그 외의 task는 동적할당 방식을 사용한다. 동적 우선순위를 할당받을때 task의 priority는 그의 interactivity에 따라 결정된다. 즉 task의 sleep time 길면 길수록 더 높은 우선순위를 받게 되는 것이다.

### Time quantum 

task의 priority는 실행순서 뿐만 아니라 할당받는 zpu-time, 즉 task의 time-quantum 을 결정하는 기준이 된다. 부여된 priority가 높으면 높을수록 더 많은 cpu-time을 할당받고 반대의 경우 낮은 cpu-time을 받게 되는데 이로 인해 real-time task는 다른 task들보다 항상 더 많은 시간을 할당받는 결과가 나오게 된다.

## 문제점



