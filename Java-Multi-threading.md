# About
Multi-threading allows concurrent execution of two or more parts of a program for maximum utilization of CPU. A single core processor/CPU can handle single set of instructions at a time. That means, though it can manage lot many threads at once, at any point of time, only one thread gets the execution time. Still, multi-threading helps save the time, as in single thread operation when thread is doing IO, processor is simply idle doing nothing. This idle time gets used in case of multi-threading. Though multi-threading has an overhead of context switching (between threads), the overhead is much lower as compared to context switch between the processes. This is mainly because threads uses a shared memory area as compared to separate memory allocation by processes.

Threads can be created by two mechanisms:
1. Extending the Thread class
2. Implementing the Runnable Interface

**Note:** Both (Thread class & Runnable interface) provide run() method, which must be overridden by their sub classes. However, its only the Thread class that provides start() method that needs to be invoked (no overriding) to start the thread. Thus in both the mechanism a Thread object must be created to start the thread.

# Create a Thread by Extending the Thread class
- As a first step, you need to override run() method defined in Thread class.
- As a second step, you will instantiate a Thread object (i.e instantiate the above class)
- Once a Thread object is created, you can start it by calling start() method, which executes the run() method.
- If we extend the Thread class, our class cannot extend any other class because Java doesn’t support multiple inheritance
```
class MultithreadingDemo extends Thread {
	private int threadNumber;

	public MultithreadingDemo(int number){
		threadNumber = number;
	}

        @Override
	public void run() {
		System.out.println ("Thread " + threadNumber + " is running");
		//do something
	}

	public static void main(String[] args) {
		for (int i=0; i<8; i++) {
			MultithreadingDemo object = new MultithreadingDemo(i);
			object.start();
		}
	}
}
```
# Create a Thread by Implementing the Runnable Interface
- As a first step, you need to implement a run() method provided by Runnable interface.
- As a second step, you will instantiate a Thread object, by passing runnable object as constructor argument
- Once a Thread object is created, you can start it by calling start() method, which executes the run() method.
```
class MultithreadingDemo implements Runnable{
	private int threadNumber;

	public MultithreadingDemo(int number){
		threadNumber = number;
	}

        @Override
	public void run() {
		System.out.println ("Thread " + threadNumber + " is running");
		//do something
	}

	public static void main(String[] args) {
		for (int i=0; i<8; i++) {
			Thread object = new Thread(new MultithreadingDemo());
			object.start();
		}
	}
}
```

# Synchronization & Locks(Monitors)
Multi-threaded programs often come to a situation where multiple threads try to access the same resources and finally produce erroneous and unforeseen results. Synchronization in java is the capability to control the access of multiple threads to any shared resource. Synchronization is built around an internal entity known as the lock or monitor. Every object (and class) has a lock associated with it. By convention, a thread that needs consistent access to an object's fields has to acquire the object's (or class's) lock before accessing them, and then release the lock when it's done with them. 

Synchronization keyword can be used in two ways:
- Synchronized method: 
```
public synchronized void doX(){
	//access shared variables & resources
}
```
- Synchronized block
```
public void doX() {
    synchronized(obj-or-class-reference) {
    //access shared variables & resources
    }
    //do other things
}
```
- In case of method synchronization, we do not have to pass the object separately, which means locking happens on the object on which the method is being invoked. However, if the method is static, class level lock get acquired.
- In case of block synchronization, we can pass current object (this) or any member variable object from that class. If you want to acquire the class level lock, you can pass <class_name>.class for reference.
- Synchronization method or block can be part of any class, and need not be necessarily part of the class that implements/extends the Runnable/Thread.

### Class level vs object level lock
- If you make any static method as synchronized, the lock will be on the class (not on object).
```
public static synchronized void doX(){
	//access shared variables & resources
}
```
- Lock on class can also be obtained by passing <class-name>.class instead of object-reference to synchronized block.
```
static void printTable(int n) {  
   synchronized (Table.class) {   //class reference for class level lock 
   //access shared variables & resources  
   }  
}  
```
### join() & sleep() from Thread class
- **join()** => The join() method waits for a thread to die. In other words, it causes the currently running threads to stop executing until the thread it joins with completes its task.
- **join(long milliseconds)** => It will put the current thread on wait until the thread on which it is called is dead or wait for specified time (milliseconds).
- **sleep(long milliseconds)** => The Thread.sleep() method is used to make a thread sleep for the specified amount of time. If a thread sleeps, the thread scheduler picks up another thread and so on. sleep() simply stalls the execution at that point without releasing the lock (if any). So, if sleep() is called within a synchronized block/method, it will not allow any other thread to execute that block/method
  
### wait(), notify(), notifyAll() from Object class
- **wait()** => The java.lang.Object.wait() causes current thread to wait until another thread invokes the notify() method or the notifyAll() method on the same object. Other variances (wait (long milliseconds))puts the current thread in wait for specific amount of time before they wake up. wait() is equivalent to wait(0) i.e no time expiry for waiting.
  - The current thread must own the object's monitor/lock, and thus wait() must be called within a synchronized method/block. 
  - By executing wait(), the thread releases ownership of this monitor and waits until another thread notifies this threads to wake up. After waking up, the thread then waits until it can re-obtain ownership of the monitor and resumes execution. 
- **notify()** => notify method wakes up only one thread waiting on the object and that thread starts execution. So if there are multiple threads waiting for an object, this method will wake up only one of them. The choice of the thread to wake depends on the OS implementation of thread management.
- **notifyAll()** => notifyAll method wakes up all the threads waiting on the object, although which one will process first depends on the OS implementation.

### Few points to note
- Only synchronized block/method leads to object/class lock, and anything happening outside such method/blocks would certainly be related to a thread but not locks/monitor.
- In case of wait(), notify(), notifyAll() locks are released/acquired when they are invoked (it would be more accurate to say that process of releasing/acquiring is kicked off) on the resource object it is being called upon. join() also internally calls wait() and behaves the same way, but you need to understand that join() is called on thread object, and thus the lock of that thread comes into play.
- Unlike above method calls, sleep() never releases any locks (if it has any - in case being called from synchronized block/method)

### volatile
Using volatile is yet another way (like synchronized) of making class thread safe. If two threads run on different processors/CPU (which happens in multi-core systems), each thread may have its own local copy of shared variable. If one thread modifies its value, the change might not reflect in the original one in the main memory instantly. This depends on the write policy of cache. Now the other thread is not aware of the modified value which leads to data inconsistency. volatile keyword guarantees visibility of changes to variables across threads. The Java volatile keyword is used to mark a Java variable as "being stored in main memory". More precisely that means, that every read of a volatile variable will be read from the computer's main memory, and not from the CPU cache, and that every write to a volatile variable will be written to main memory, and not just to the CPU cache. 
 ![memory management in multi-core system](http://tutorials.jenkov.com/images/java-concurrency/java-volatile-1.png)

# Q&A
- **What is context switching?** => In Context switching the state of the process (or thread) is stored so that it can be restored and execution can be resumed from the same point later. Context switching enables the multiple processes to share the same CPU (and multiple threads to share the same process).

- **Difference between wait() & sleep()?** => Though both wait and sleep put current thread on waiting state, they are completely different in terms of behavior and use cases: 
  - Thread.sleep(long milliseconds) is meant for introducing pause, releasing CPU and giving another thread an opportunity to execute while wait is used for inter thread communication in Java.
  - wait() releases the lock, where as sleep() does not release the lock (if any)
  - wait() is defined in Object class and thus can be called on any object, where as sleep() is a static method in Thread class(), so must be called on Thread class.
  - wait() (along with notify and notifyAll) is about inter thread communication, where as sleep() is simply about introducing pause to current thread.

- **Why must wait() always be in synchronized block/method?** => A wait() only makes sense when there is also a notify(), so it's always about communication between threads, and that needs synchronization to work correctly. Semantically, you never just wait(). You need some condition to be satsified, and if it is not, you wait until it is. So what you really do is
```
if(!condition){
    wait();
}
```
But the condition is being set by a separate thread, so in order to have this work correctly you need synchronization.

- **why wait is always inside a loop?** => Just because your thread quit waiting doesn't mean the condition you are looking for is true:
  - You can get spurious wake-ups (meaning that a thread can wake up from waiting without ever having received a notification), or
  - The condition can get set, but a third thread makes the condition false again by the time the waiting thread wakes up (and reacquires the monitor).
```
To deal with these cases what you really need is always some variation of this:
synchronized(lock){
    while(!condition){
        lock.wait();
    }
}
```
- **Why to use volatile keyword and not synchronization blocks?** => let’s take a look at two important features of locks and synchronization.
  - Mutual Exclusion: It means that only one thread or process can execute a block of code (critical section) at a time.
  - Visibility: It means that changes made by one thread to shared data are visible to other threads.

 Java’s synchronized keyword guarantees both mutual exclusion and visibility. If we make the code blocks (that modifies the value of shared variable) synchronized, only one thread can enter the block and changes made by it will be reflected in the main memory. All other thread trying to enter the block at the same time will be blocked and put to sleep. In some cases we may only desire the visibility and not atomicity. Use of synchronized in such situation is an overkill and may cause scalability problems. Here volatile comes to the rescue. Volatile variables have the visibility features of synchronized but not the atomicity features. However, use of volatile is limited to very restricted set of cases as most of the times atomicity is desired.

# Examples
#### example of synchronized method  
```
class Table{  
   synchronized void printTable(int n){//synchronized method  
       for(int i=1;i<=5;i++){  
           System.out.println(n*i);  
           try{  
              Thread.sleep(400);  
           }catch(Exception e){System.out.println(e);}  
       }  
      
    }  
}  
```
```      
class MyThread1 extends Thread{  
    Table t;  
    MyThread1(Table t){  
        this.t=t;  
    }  
    
    public void run(){  
        t.printTable(5);  
    }  
}
```
```
class MyThread2 extends Thread{  
    Table t;  
    MyThread2(Table t){  
        this.t=t;  
    }
  
    public void run(){  
        t.printTable(100);  
    }  
}  
```
```   
public class TestSynchronization2{  
    public static void main(String args[]){  
        Table obj = new Table();//only one object  
        MyThread1 t1=new MyThread1(obj);  
        MyThread2 t2=new MyThread2(obj);  
        t1.start();  
        t2.start();  
    }  
}  
```
```
    Output: 5
       10
       15
       20
       25
       100
       200
       300
       400
       500
```
#### Synchronized method using anonymous class  
```
class Table{  
    synchronized void printTable(int n){//synchronized method  
        for(int i=1;i<=5;i++){  
            System.out.println(n*i);  
            try{  
                Thread.sleep(400);  
            }catch(Exception e){System.out.println(e);}  
        }  
      
    }  
}  
```
```   
public class TestSynchronization3{  
    public static void main(String args[]){  
        final Table obj = new Table();//only one object    
    
        Thread t1=new Thread(){  
            public void run(){  
                obj.printTable(5);  
            }  
        };  
    
        Thread t2=new Thread(){  
            public void run(){  
                obj.printTable(100);  
            }  
        };  
    
        t1.start();  
        t2.start();  
    }  
}  
```
```
    Output: 5
       10
       15
       20
       25
       100
       200
       300
       400
       500
```
#### Example for join() method
```
class TestJoinMethod1 extends Thread{  
    public void run(){  
        for(int i=1;i<=5;i++){  
            try{  
                Thread.sleep(500);  
            }catch(Exception e){System.out.println(e);}  
            System.out.println(i);  
        }  
    }  
    
    public static void main(String args[]){  
        TestJoinMethod1 t1=new TestJoinMethod1();  
        TestJoinMethod1 t2=new TestJoinMethod1();  
        TestJoinMethod1 t3=new TestJoinMethod1();  
        t1.start();  
        try{  
            t1.join();  
        }catch(Exception e){System.out.println(e);}  
      
        t2.start();  
        t3.start();  
    }  
}  
```
```
Output:1
       2
       3
       4
       5
       1
       1
       2
       2
       3
       3
       4
       4
       5
       5
```
You can see in the above example,when t1 completes its task then t2 and t3 starts executing.
#### Example for join(long miliseconds) method
```
class TestJoinMethod2 extends Thread{  
    public void run(){  
        for(int i=1;i<=5;i++){  
            try{  
                Thread.sleep(500);  
            }catch(Exception e){System.out.println(e);}  
            System.out.println(i);  
        }  
    }  
    
    public static void main(String args[]){  
        TestJoinMethod2 t1=new TestJoinMethod2();  
        TestJoinMethod2 t2=new TestJoinMethod2();  
        TestJoinMethod2 t3=new TestJoinMethod2();  
        t1.start();  
        try{  
            t1.join(1500);  
        }catch(Exception e){System.out.println(e);}  
      
        t2.start();  
        t3.start();  
    }  
}  
```
```
Output:1
       2
       3
       1
       4
       1
       2
       5
       2
       3
       3
       4
       4
       5
       5
```
In the above example, join method makes current execution to wait for 1500 milliseconds so that t1 can complete (part of) its task. It release the flow after 1500 msec. However, if t1 would have completed the flow (in say 1200 msec), it would have released the flow earlier only.

#### Example for wait(), notify(), notifyAll()
Message - A java bean class on which threads will work and call wait and notify methods.
```
public class Message {
    private String msg; 
    public Message(String str){
        this.msg=str;
    }
    public String getMsg() {
        return msg;
    }
    public void setMsg(String str) {
        this.msg=str;
    }
}
```
Waiter - A class that will wait for other threads to invoke notify methods to complete it’s processing. Notice that Waiter thread is owning monitor on Message object using synchronized block.
```
public class Waiter implements Runnable{
    private Message msg;
    public Waiter(Message m){
        this.msg=m;
    }

    @Override
    public void run() {
        String name = Thread.currentThread().getName();
        synchronized (msg) {
            try{
                System.out.println(name+" waiting to get notified at time:"+System.currentTimeMillis());
                msg.wait();
            }catch(InterruptedException e){
                e.printStackTrace();
            }
            System.out.println(name+" waiter thread got notified at time:"+System.currentTimeMillis());
            //process the message now
            System.out.println(name+" processed: "+msg.getMsg());
        }
    }
}
```
Notifier - A class that will process on Message object and then invoke notify method to wake up threads waiting for Message object. Notice that synchronized block is used to own the monitor of Message object.
```
public class Notifier implements Runnable {
    private Message msg;
    public Notifier(Message msg) {
        this.msg = msg;
    }

    @Override
    public void run() {
        String name = Thread.currentThread().getName();
        System.out.println(name+" started");
        try {
            Thread.sleep(1000);
            synchronized (msg) {
                msg.setMsg(name+" Notifier work done");
                msg.notify();
                // msg.notifyAll();
            }
        } catch (InterruptedException e) {
            e.printStackTrace();
        }   
    }
}
```
WaitNotifyTest - Test class that will create multiple threads of Waiter and Notifier and start them.
```
public class WaitNotifyTest {
    public static void main(String[] args) {
        Message msg = new Message("process it");
        Waiter waiter = new Waiter(msg);
        new Thread(waiter,"waiter").start();
        
        Waiter waiter1 = new Waiter(msg);
        new Thread(waiter1, "waiter1").start();
        
        Notifier notifier = new Notifier(msg);
        new Thread(notifier, "notifier").start();
        System.out.println("All the threads are started");
    }
}
```
When we will invoke the above program, we will see below output but program will not complete because there are two threads waiting on Message object and notify() method has wake up only one of them, the other thread is still waiting to get notified.
```
waiter waiting to get notified at time:1356318734009
waiter1 waiting to get notified at time:1356318734010
All the threads are started
notifier started
waiter waiter thread got notified at time:1356318735011
waiter processed: notifier Notifier work done
```
If we comment the notify() call and uncomment the notifyAll() call in Notifier class, below will be the output produced.
```
waiter waiting to get notified at time:1356318917118
waiter1 waiting to get notified at time:1356318917118
All the threads are started
notifier started
waiter1 waiter thread got notified at time:1356318918120
waiter1 processed: notifier Notifier work done
waiter waiter thread got notified at time:1356318918120
waiter processed: notifier Notifier work done
```
Since notifyAll() method wake up both the Waiter threads and program completes and terminates after execution. That’s all for wait, notify and notifyAll in java.

# References
* https://www.javatpoint.com/synchronization-in-java
* https://stackoverflow.com/questions/2779484/why-must-wait-always-be-in-synchronized-block
* http://tutorials.jenkov.com/java-concurrency/volatile.html