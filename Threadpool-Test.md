`
RejectedExecutionHandler rejectedExecutionHandler = (runnable, executor) -> {
        };

        ExecutorService executorService = new ThreadPoolExecutor(1, 1, 0, TimeUnit.SECONDS, new ArrayBlockingQueue<>
                (1), new CustomThreadFactory("etcd-ha-2"),
                rejectedExecutionHandler);

        final Runnable runnable = () -> {
            executorService.execute(new Runnable() {
                @Override
                public void run() {
                    System.out.print("hhelo,");
                }
            });
        };
        Executors.newSingleThreadScheduledExecutor(new CustomThreadFactory("etcd-ha-1")).scheduleAtFixedRate
                (runnable, 0, 2,TimeUnit.SECONDS);

    }

    static class CustomThreadFactory implements ThreadFactory {
        private final AtomicInteger threadNumber = new AtomicInteger(1);
        private final String namePrefix;

        CustomThreadFactory(String namePrefix) {
            this.namePrefix = namePrefix + "-";
        }

        public Thread newThread(Runnable r) {
            Thread t = new Thread(r, namePrefix + threadNumber.getAndIncrement());
            if (t.isDaemon())
                t.setDaemon(true);
            if (t.getPriority() != Thread.NORM_PRIORITY)
                t.setPriority(Thread.NORM_PRIORITY);
            return t;
        }
    }
`