线程池拒绝策略异常:

[java] view plain copy

java.util.concurrent.RejectedExecutionException: Task java.util.concurrent.FutureTask@427829d8 rejected from
 
java.util.concurrent.ThreadPoolExecutor@5f0345ff[Terminated, pool size = 0, active threads = 0, queued tasks = 0, completed tasks = 0]  

    at java.util.concurrent.ThreadPoolExecutor$AbortPolicy.rejectedExecution(ThreadPoolExecutor.java:2048) ~[na:1.7.0_79]  

    at java.util.concurrent.ThreadPoolExecutor.reject(ThreadPoolExecutor.java:821) [na:1.7.0_79]  

    at java.util.concurrent.ThreadPoolExecutor.execute(ThreadPoolExecutor.java:1372) [na:1.7.0_79]  

    at java.util.concurrent.AbstractExecutorService.submit(AbstractExecutorService.java:110) ~[na:1.7.0_79]  

    at com.netflix.discovery.TimedSupervisorTask.run(TimedSupervisorTask.java:62) ~[eureka-client-1.4.11.jar:1.4.11]  

    at java.util.concurrent.Executors$RunnableAdapter.call(Executors.java:471) [na:1.7.0_79]  

    at java.util.concurrent.FutureTask.run(FutureTask.java:262) [na:1.7.0_79]  

    at java.util.concurrent.ScheduledThreadPoolExecutor$ScheduledFutureTask.access$201(ScheduledThreadPoolExecutor.java:178) [na:1.7.0_79]  

    at java.util.concurrent.ScheduledThreadPoolExecutor$ScheduledFutureTask.run(ScheduledThreadPoolExecutor.java:292) [na:1.7.0_79]  

    at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1145) [na:1.7.0_79]  

    at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:615) [na:1.7.0_79]  

    at java.lang.Thread.run(Thread.java:745) [na:1.7.0_79]  


了解Java线程池原理的人应该会知道,导致这个异常可能有2种情况:

1.把线程池shutdown了,无法接收新任务

2.线程池饱和,根据设置的,或默认的拒绝策略,对新任务进行拒绝.



从"com.netflix.discovery.TimedSupervisorTask" 可以大致看出,是一个服务发现的定时任务.

Google,StackOverflow之后,也没有比较好的解释.

然后在github spring-cloud-netflix 的issue上看到一条这样的回答:


这个异常会对应用有负面影响.
所以,暂时没有好的解决方法.