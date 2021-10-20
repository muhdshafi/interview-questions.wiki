1. Iterator and List Iterator
    * The Iterator can be used in List, Set, and Queue.  
    * ListIterator can be used in List only.  
    * The Iterator can only perform remove operation while traversing the collection.  
    * ListIterator can perform ?add,? ?remove,? and ?set? operation while traversing the collection.  
2. What do you understand by BlockingQueue?  
    * Special type Queue
    * Support concurrent operations
    * for retrieval operation it wait for the queue to be non empty
    * for addition wait for available space.
3. Reverse a List
4. Sort array in Descending Order
5. Synchronized List
    * The list being synchronized only means that add, remove etc. operations are synchronized and therefore atomic. Iteration however is not and if a thread adds while another is iterating, you could get a ConcurrentModificationException.  
    * By manually synchronizing your iteration block, you ensure that the list is not modified while iterating.  
```java

import java.util.ArrayList;
import java.util.Collections;
import java.util.Iterator;
import java.util.List;

public class SynchronizedCollection {
	private static int count = 0;
	public static void main(String[] args) throws InterruptedException {
		
		List<Integer> list = Collections.synchronizedList(new ArrayList<>());
//		List<Integer> list = new ArrayList<>();

		Thread t1 = new Thread(() -> synchrIssue(list));
		Thread t2 = new Thread(() -> synchrIssue(list));
		Thread t3 = new Thread(() -> synchrIssue(list));

		t1.start();
		t2.start();
		t3.start();



		System.out.println("END"); 
	}
	public static void synchrIssue(List<Integer> list) {
		
		list.add(++count);
		synchronized (list) {
			Iterator<Integer> itr = list.iterator();
			List<Integer> values = new ArrayList<Integer>();
			while (itr.hasNext()) {
				values.add(itr.next().intValue());
			}
			System.out.println(Thread.currentThread().getName() + values);
		}


	}
}

```     
    * By using CopyOnWriteArrayList, no need to explicitly synchronize the list of iteration 

```java   

import java.util.ArrayList;
import java.util.Iterator;
import java.util.List;
import java.util.concurrent.CopyOnWriteArrayList;

public class CopyOnWriteArrayListDemo {
	private static int count = 0;

	public static void main(String[] args) throws InterruptedException {
		List<Integer> list = new ArrayList<>();
//		List<Integer> list = new CopyOnWriteArrayList<>();


		Thread t1 = new Thread(() -> synchrIssue(list));
		Thread t2 = new Thread(() -> synchrIssue(list));
		Thread t3 = new Thread(() -> synchrIssue(list));

		t1.start();
		t2.start();
		t3.start();

	}
	
	public static void synchrIssue(List<Integer> list) {
		
		list.add(count++);
		
		Iterator<Integer> itr = list.iterator();
		while (itr.hasNext()) {
			System.out.println(itr.next().intValue());
		}

	}

}

```     
 