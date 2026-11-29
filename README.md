# Huffman Coding Using Python

## Aim

To implement Huffman coding to compress the data using Python.

## Software Required

- Anaconda – Python 3.7

## Algorithm

### Step 1:

Get the input string.

### Step 2:

Calculate the frequency of occurrence of each character.

### Step 3:

Create tree nodes.

### Step 4:

Construct the Huffman tree based on character frequencies.

### Step 5:

Generate the Huffman code for each character.

### Step 6:

Print the characters and their Huffman codes.

## Program

### Step 1: Get the Input String

```python
# Get the input string
input_string = "JEYAARIKARAN"
```

### Step 2: Calculate Character Frequency

```python
# Calculate frequency of each character
frequency = {}

for char in input_string:
    if char in frequency:
        frequency[char] += 1
    else:
        frequency[char] = 1
```

### Step 3: Create Tree Nodes

```python
# Create tree nodes
nodes = [[char, freq] for char, freq in frequency.items()]
```

### Step 4: Construct the Huffman Tree

```python
# Main function to implement Huffman coding

while len(nodes) > 1:

    # Sort nodes based on frequency
    nodes = sorted(nodes, key=lambda x: x[1])

    # Pick two smallest nodes
    left = nodes.pop(0)
    right = nodes.pop(0)

    # Create a new node with combined frequency
    new_node = [[left, right], left[1] + right[1]]
    nodes.append(new_node)

# The final node is the Huffman tree
huffman_tree = nodes[0]
```

### Step 5: Generate Huffman Codes

```python
huffman_codes = {}

def generate_codes(tree, code=""):
    if isinstance(tree[0], str):
        # If it is a leaf node
        huffman_codes[tree[0]] = code
    else:
        # If it is an internal node, recurse
        generate_codes(tree[0][0], code + "0")
        generate_codes(tree[0][1], code + "1")

generate_codes(huffman_tree)
```

### Step 6: Display Huffman Codes

```python
# Print the characters and their Huffman codes
print("Character | Huffman Code")
print("-------------------------")

for char, code in huffman_codes.items():
    print(f"    {char}    |    {code}")
```

## Output

<img width="212" height="192" alt="image" src="https://github.com/user-attachments/assets/e0eeb866-50b5-4872-9ab8-e30fbd369b64" />


## Result

Thus, Huffman coding was successfully implemented to compress the data using Python programming.
