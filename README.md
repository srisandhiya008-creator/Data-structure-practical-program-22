# Queue using list
queue = []

# Enqueue (Add customer)
def enqueue(item):
    queue.append(item)
    print(item, "added to queue")

# Dequeue (Serve customer)
def dequeue():
    if len(queue) == 0:
        print("Queue is empty")
    else:
        print(queue.pop(0), "served")

# Display queue
def display():
    print("Current Queue:", queue)

# Example
enqueue("Customer1")
enqueue("Customer2")
enqueue("Customer3")

display()

dequeue()
display()# Data-structure-practical-program-22
