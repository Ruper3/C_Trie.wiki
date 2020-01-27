#Welcome to the C_Trie wiki!
#structs
## node
### attributes
* letter - save a 1 byte char.
* count - long unsigned int that count the number of time it exist in the trie under a specific parent.
* children[n] - array of children nodes, set to 27 but should/can be changed to any number of the need of the program.
 
### methods
* init_node - takes a char input, returns a node pointer. dynamically allocate memory checks if allocation was successful.
* release_node - takes a node pointer, recursively check of the node have children and free the memory of the children first, the function was implemented like this for safety measures.
* set_child - takes a node pointer and a letter, init a node with the letter and set the new node to be a child of the node got in the input (standardization will be featured soon).

## trie
### attributes
* root - a pointer to the head of the trie, the root will hold a symbolic char to symbolize a start or end of a word in the trie.
* size - integer that count the number of words in the trie. may be changed since the root count can also store the number of words in the trie.
* longest_string - how the length of the longest word in the trie. it make it easier and faster in methods like print_trie.

### methods
* init_trie - create a new trie, set root to a new node with the letter '$' by default.
* release_trie - takes a trie and free the allocated memory for it by freeing the root memory with the function release_node (trie will free the memory recursively).
* insert - takes a trie point and a string point, for every char of the string if the node of the char not exist, it's creating a new one else add 1 to the node count. 
* print_trie - takes a trie and a boolean enum, print the trie in a alphabetic order if boolean is true, if false it will be printed in a reversed alphabetic order.
* get_string - a helper method for print_trie and should not be touched.
* get_string_reversed - a helper method for print_trie and should not be touched.

#enums
## boolean - TRUE = 1 , FALSE = 0.