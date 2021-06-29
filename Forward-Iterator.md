## Requirements
Your ForwardIterators must fullfil all requirements of [Input-Iterator](Input-Iterator) but must also match ``std::regular`` (which also implies ``std::equality_comparable``) concept.

## Example
```cpp
#include <Simple-Iterator/iterator_interface.hpp>

inline std::array<int, 10> globalArray;

struct MyForwardIterator : public sl::itr::iterator_interface<MyForwardIterator , std::forward_iterator_tag, int>
{
	int index = 0;
	MyForwardIterator () = default;
	bool operator =(const MyForwardIterator&) const = default;

	int& get() const
	{
		return globalArray[index];
	}

	void increment()
	{
		++index;
	}
};```