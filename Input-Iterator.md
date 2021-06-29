## Requirements
Your InputIterators must match std::default_initializable and std::movable concept.  
Note: The Input Iterator doesn't have to be copyable. If it isn't than the post-increment operator will switch to a overload with return type of ``void``.  

Beside the mentioned, they must provide the following functions:
```cpp
value_type get() const;
```
This functions should return the pointed-to object.
Note: The return type doesn't have to be the used value_type, it could also be a simple (const) reference. 

```cpp
void increment();
```
This function should advance the state by 1.

## Example
```cpp
#include <Simple-Iterator/iterator_interface.hpp>

inline std::array<int, 10> globalArray;

struct MyInputIterator : public sl::itr::iterator_interface<MyInputIterator, std::input_iterator_tag, int>
{
	int index = 0;
	TestInputIterator() = default;
	bool operator =(const MyInputIterator&) const = default;

	int get() const
	{
		return globalArray[index];
	}

	void increment()
	{
		++index;
	}
};```