## Requirements
Your Bidirectional-Iterators must fullfil all requirements of [Forward-Iterator](Forward-Iterator) but must also implement the following function.
```cpp
void decrement();
```
This function should advance the state by -1.

## Example
```cpp
#include <Simple-Iterator/iterator_interface.hpp>

inline std::array<int, 10> globalArray;

struct MyBidirectionalIterator : public sl::itr::iterator_interface<MyBidirectionalIterator , std::bidirectional_iterator_tag, int>
{
	int index = 0;
	MyBidirectionalIterator() = default;
	bool operator =(const MyBidirectionalIterator&) const = default;

	int& get() const
	{
		return globalArray[index];
	}

	void increment()
	{
		++index;
	}

	void decrement()
	{
		--index;
	}
};```