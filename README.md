# Linear-Search-in-python
This project demonstrates the Linear Search algorithm, one of the simplest and most fundamental searching techniques in computer science. The algorithm sequentially checks each element in a list (or array) until it finds the target value or reaches the end of the list.

def linear_search(arr, target):
    for i in range(len(arr)):
        if arr[i] == target:
            return i  # Return the index where the element is found
    return -1  # Return -1 if element not found

# Example usage
data = [10, 25, 30, 45, 50]
target = 30

result = linear_search(data, target)

if result != -1:
    print(f"Element {target} found at index {result}.")
else:
    print(f"Element {target} not found in the list.") ").split()
    my_list = [int(a) for a in elements]
    target = int(input("Enter the element to searcvh for: "))
    index = linear_search (my_list, target)
    if index != -1
    print("Element",target,"found at index",index)
    else:
    print("Element",target,"not found in the list.")
    #output
    Enter the element of the list (space-separated):
    12 34 45 67 89 77
    Enter the element to search for :77
    Element 77 found at index 5
