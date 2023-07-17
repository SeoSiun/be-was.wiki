- 병렬 프로그래밍(동기화가 필요한 상황)에서 유용하게 사용할 수 있는 유틸리티 클래스 등 다양한 툴을 제공하는 패키지
    - 유틸리티 클래스
        - 인스턴스 변수, 메소드를 제공하지 않고, static 변수, 메소드만을 제공하는 클래스

            → 인스턴스가 필요없으므로 생성자를 private으로 선언해 외부에서 인스턴스를 생성할 수 없도록 해줌
        - 클래스의 본래 목적인 ‘데이터와 데이터 처리를 위한 로직의 캡슐화’가 아닌 
        ‘비슷한 기능의 메소드와 상수를 모아서 캡슐화’한 것


## 왜 필요한가요? (feat. [쓰레드 (Thread)](https://github.com/SeoSiun/be-was/wiki/%EC%93%B0%EB%A0%88%EB%93%9C-(Thread)))

- 쓰레드는 Task를 비동기적으로 동작시킬 수 있는 방법을 제공
    - Task: 논리적인 업무의 단위,
- 하지만 이 경우 아래와 같은 문제가 발생할 수 있다.
    - 쓰레드의 작업이 끝난 후 결과를 반환 받는 것이 불가능
    - 매번 Thread를 생성하고 종료하는데에 따른 오버헤드 발생
    - 쓰레드 관리의 어려움
    

⇒  쓰레드의 작업이 끝난 후 결과를 반환받을 수 있도록 해주는 Callable, Future

쓰레드의 생성, 관리를 위한 쓰레드 풀 관련 기능을 담당하는 Executor를 사용해 위와 같은 문제를 해결 가능!

### 

## Callable

- 스레드 사용을 위해서는 Runnable을 구현해야 하는데, Runnable.run()은 리턴값이 없으며 Exception을 throw할 수 없음.
    
    ```java
    package java.lang;
    
    public interface Runnable {
        public abstract void run();
    }
    ```
    
- Runnable과 Callable 모두 다른 Thread에 의해 실행될 수 있는 인스턴스를 위해 설계된 것!
- 리턴 값이 필요하거나 Exception을 발생시켜야 하는 경우 Callable을 사용할 수 있다!
    
    ```java
    package java.util.concurrent;
    
    public interface Callable<V> {
        V call() throws Exception;
    }
    ```
    

- cf) Executors class 내에는 다른 일반적인 form을 Callable로 변환하기 위한 유틸리티 메소드가 구현되어 있음
    
    ```java
    public class Executors {
    
    	...
    
    	public static <T> Callable<T> callable(Runnable task, T result) {
    		if (task == null)
    		    throw new NullPointerException();
    		return new RunnableAdapter<T>(task, result);
    	}
    
    	...
    
    	private static final class RunnableAdapter<T> implements Callable<T> {
        private final Runnable task;
        private final T result;
        RunnableAdapter(Runnable task, T result) {
          this.task = task;
          this.result = result;
        }
        public T call() {
          task.run();
          return result;
        }
        public String toString() {
          return super.toString() + "[Wrapped task = " + task + "]";
        }
      }
    
    	...
    
    }
    ```
    

### 사용법

1. 아래와 같이 Executor.execute(), FutureTask.get()을 통해 Callable을 실행하고 그 결과값을 가져올 수 있음.
    
    ```java
    static class MyCallable implements Callable<String> {
    	@Override
    	public String call() throws Exception {
    	    // Do some task
    			return "Some String";
    	}
    
    	public static void main(String[] args) throws ExecutionException, InterruptedException {
    		Callable<String> callable = new MyCallable();
    		FutureTask futureTask = new FutureTask(callable);
    		ExecutorService executor = ... 
    
    		// 실행-!
    		executor.execute(futureTask);
    		
    		// Callable.call()이 호출되어 결과가 리턴되기를 기다림
    		System.out.println("result : " + futureTask.get());
    	}
    }
    ```
    
2. 아래와 같이 Thread Pool 생성 후, ExecutorService.submit(), Future.get()을 이용해 Callable 결과를 받을 수 있음.
    
    ```java
    Callable<String> callable = new MyCallable();
    
    // Thread Pool 생성
    ExecutorService executorService = Executors.newChachedThreadPool();
    
    // submit()으로 Callable task를 전달하고, Future 인스턴스를 리턴받음 (작업 시작-!)
    Future<String> submit = executorService.submit(callable);
    
    // Future.get()으로 Callable.call()의 작업 결과를 받음
    String result = submit.get();
    
    // 작업이 끝나면 Thread Pool을 종료해줘야 한다!
    executorService.shutdown();
    ```
    

### 

## Future

- 비동기 계산의 결과를 나타내는 인터페이스
- Future는 아래와 같이 구현되어 있음
    
    ```java
    public interface Future<V> {
    	/**
    	/* 해당 작업을 취소하려고 시도함. 이미 해당 작업이 완료/취소된 경우 실패(false)
    	/* cancel() 호출 후 isDone()은 항상 true리턴, isCancel()은 cancel() 
    	/* 리턴값이 true인 경우에만 true 리턴
    	**/
      boolean cancel(boolean mayInterruptIfRunning);
    
      boolean isCancelled();
      boolean isDone();
    
    	/**
    	/* 필요하다면 계산이 끝날 때까지 기다렸다가 계산 결과값을 리턴
    	**/
      V get() throws InterruptedException, ExecutionException;
      V get(long timeout, TimeUnit unit)
          throws InterruptedException, ExecutionException, TimeoutException;
    }
    ```
    

### FutureTask

- Future, Runnable를 implement한 class, 취소가능한 비동기 작업
- Callable, Runnable 인스턴스를 wrapping할 때 사용될 수 있다
- Runnable을 implement했기 때문에 Executor로 실행시킬 수 있음
    - 2.와 같이 Executor.submit()을 통해 Callable 인스턴스를 넘긴 뒤, Future 인스턴스를 리턴받지 않고
    1.과 같이 Executor.execute() 형태로 바로 실행시킬 수 있다.
- FutureTask는 아래와 같이 구현되어 있다.
    
    ```java
    public class FutureTask<V> implements RunnableFuture<V> {
    
    	...
    
    	public FutureTask(Callable<V> callable) {
          if (callable == null)
              throw new NullPointerException();
          this.callable = callable;
          this.state = NEW;       // ensure visibility of callable
      }
      public FutureTask(Runnable runnable, V result) {
          this.callable = Executors.callable(runnable, result);
          this.state = NEW;       // ensure visibility of callable
      }
    
    	...
    
    }
    
    // run()을 성공적으로 실행하면 Future 인스턴스를 리턴하고, 이를 통해 결과값에 접근 가능
    public interface RunnableFuture<V> extends Runnable, Future<V> {
        void run();
    }
    ```
    

### 

## Executor

- Task 등록과 실행을 분리하는 표준적인 방법
- submit된 Runnable task를 실행하는 객체
- 명시적으로 Thread를 생성하는 대신 사용됨
    - 즉, `new Thread(new RunnableTask()).start()` 대신
        
        `Executor executor = anExecutor();
         executor.execute(new RunnableTask());` 를 쓸 수 있음.
        
- Executor는 아래와 같이 구현되어 있다-!
    
    ```java
    public interface Executor {
        void execute(Runnable command);
    }
    ```
    

### ExecutorService

- Executor를 extends한 인터페이스
- Executor + Task 생명주기 관리 기능
- cf) Executors class내에 정의되어 있는 유틸리티 메소드를 통해 ExecutorService 객체를 생성할 수 있다.
    
    ```java
    public class Executors {
      public static ExecutorService newFixedThreadPool(int nThreads) {
          return new ThreadPoolExecutor(nThreads, nThreads,
                                        0L, TimeUnit.MILLISECONDS,
                                        new LinkedBlockingQueue<Runnable>());
      }
      public static ExecutorService newWorkStealingPool(int parallelism) {
          return new ForkJoinPool
              (parallelism,
               ForkJoinPool.defaultForkJoinWorkerThreadFactory,
               null, true);
      }
      public static ExecutorService newWorkStealingPool() {
          return new ForkJoinPool
              (Runtime.getRuntime().availableProcessors(),
               ForkJoinPool.defaultForkJoinWorkerThreadFactory,
               null, true);
      }
      public static ExecutorService newFixedThreadPool(int nThreads, ThreadFactory threadFactory) {
          return new ThreadPoolExecutor(nThreads, nThreads,
                                        0L, TimeUnit.MILLISECONDS,
                                        new LinkedBlockingQueue<Runnable>(),
                                        threadFactory);
      }
      public static ExecutorService newSingleThreadExecutor() {
          return new FinalizableDelegatedExecutorService
              (new ThreadPoolExecutor(1, 1,
                                      0L, TimeUnit.MILLISECONDS,
                                      new LinkedBlockingQueue<Runnable>()));
      }
      public static ExecutorService newSingleThreadExecutor(ThreadFactory threadFactory) {
          return new FinalizableDelegatedExecutorService
              (new ThreadPoolExecutor(1, 1,
                                      0L, TimeUnit.MILLISECONDS,
                                      new LinkedBlockingQueue<Runnable>(),
                                      threadFactory));
      }
      public static ExecutorService newCachedThreadPool() {
          return new ThreadPoolExecutor(0, Integer.MAX_VALUE,
                                        60L, TimeUnit.SECONDS,
                                        new SynchronousQueue<Runnable>());
      }
      public static ExecutorService newCachedThreadPool(ThreadFactory threadFactory) {
          return new ThreadPoolExecutor(0, Integer.MAX_VALUE,
                                        60L, TimeUnit.SECONDS,
                                        new SynchronousQueue<Runnable>(),
                                        threadFactory);
      }
    }
    ```
    
- ExecutorService는 아래와 같이 구현되어 있다.
    
    ```java
    public interface ExecutorService extends Executor {
    		/**
    		/* 더이상 쓰레드풀에 Task를 추가하지 못하도록 하며,
    		/* 처리중인 Task가 모두 완료되면 쓰레드풀을 종료시킴.
    		**/
        void shutdown();
    		
    		/**
    		/* 실행중인 모든 Task를 종료하려고 시도
    		/* 대기중인 작업의 처리를 중단하고, 대기중인 Task 목록을 리턴
    		/* 일반적으로 Thread.interrupt()를 통해 취소됨.
    		**/
        List<Runnable> shutdownNow();
    
        boolean isShutdown();
        boolean isTerminated();
    
    		/**
    		/* 지정된 시간동안 이미 수행중인 task가 끝나기를 기다림.
    		/* 시간동안 끝나지 않으면 false를 리턴하는데, 
    		/* 이때 shutDownNow()를 호출해 실행중인 Task를 모두 강제 종료 시킬 수 있음.
    		**/
        boolean awaitTermination(long timeout, TimeUnit unit)
            throws InterruptedException;
    
    		/**
    		/* 멀티쓰레드로 처리할 리턴값이 있는 Task를 등록
    		/* 리턴 값에 접근할 수 있도록 Future 인스턴스를 리턴하며
    		/* Future.get()을 통해 결과를 얻을 수 있음.
    		**/
        <T> Future<T> submit(Callable<T> task);
        <T> Future<T> submit(Runnable task, T result);
        Future<?> submit(Runnable task);
    
    		/**
    		/* 주어진 Task 목록을 모두 실행한 뒤, 결과값을 Future List로 리턴
    		**/
        <T> List<Future<T>> invokeAll(Collection<? extends Callable<T>> tasks)
            throws InterruptedException;
        <T> List<Future<T>> invokeAll(Collection<? extends Callable<T>> tasks,
                                      long timeout, TimeUnit unit)
            throws InterruptedException;
    
    		/**
    		/* 주어진 Task 중 첫번째로 끝낸 결과를 반환하고 나머지는 무시.
    		**/
        <T> T invokeAny(Collection<? extends Callable<T>> tasks)
            throws InterruptedException, ExecutionException;
        <T> T invokeAny(Collection<? extends Callable<T>> tasks,
                        long timeout, TimeUnit unit)
            throws InterruptedException, ExecutionException, TimeoutException;
    }
    ```
