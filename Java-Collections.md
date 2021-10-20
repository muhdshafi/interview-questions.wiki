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

	public static void main(String[] args) throws InterruptedException {

		List<Integer> list = Collections.synchronizedList(new ArrayList<>());
//		List<Integer> list = new ArrayList<>();

		Thread t1 = new Thread(() -> list.add(1));
		Thread t2 = new Thread(() -> list.add(2));
		Thread t3 = new Thread(() -> list.add(3));

		t1.start();
		t2.start();
		t3.start();

//		Thread.sleep(1);
		
//		synchronized (list) {
			Iterator<Integer> itr = list.iterator();
			while (itr.hasNext()) {
				System.out.println(itr.next().intValue());
			}
//		}

		System.out.println("END");
	}

}
```  

 