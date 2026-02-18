queue=[]
while True:
    print("1.Enqueue 2.Dequeue 3.Display 4.Exit")
    ch=int(input())
    if ch==1:
        queue.append(int(input("Enter value: ")))
    elif ch==2:
        if queue:
            print("Dequeued:",queue.pop(0))
        else:
            print("Queue Empty")
    elif ch==3:
        print("Queue:",queue)
    else:
        break
        
OUTPUT:
1.Enqueue 2.Dequeue 3.Display 4.Exit
1
Enter value: 10
1.Enqueue 2.Dequeue 3.Display 4.Exit
1
Enter value: 20
1.Enqueue 2.Dequeue 3.Display 4.Exit
3
Queue: [10, 20]
1.Enqueue 2.Dequeue 3.Display 4.Exit
2
Dequeued: 10
1.Enqueue 2.Dequeue 3.Display 4.Exit
3
Queue: [20]
1.Enqueue 2.Dequeue 3.Display 4.Exit
4
