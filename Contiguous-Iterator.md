## Requirements
Your Contiguous-Iterators must fullfil all requirements of [Random-Access-Iterator](Random-Access-Iterator) but must also implement the following function.
```cpp
pointer get_ptr() const;
```
This functions should return a pointer to the current pointed object.  
<span style="background-color: #FFFF00">Note: This function is not required, if your ``get()`` function returns an actual reference. Then the address can be taken of that reference.</span>

## Full-Example
```cpp
#include <Simple-Iterator/iterator_interface.hpp>

inline std::array<int, 10> globalArray;

struct MyContiguousIterator : public sl::itr::iterator_interface<MyContiguousIterator, std::contiguous_iterator_tag, int>
{
	int index = 0;
	MyContiguousIterator() = default;
	auto operator <=>(const MyContiguousIterator&) const = default;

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

	void advance(std::ptrdiff_t distance)
	{
		index += distance;
	}

	std::ptrdiff_t distance(MyContiguousIterator other) const
	{
		return static_cast<std::ptrdiff_t>(index - other.index);
	}

	int* get_ptr() const
	{
		return &globalArray[index];
	}
};
```

## Minimal Example
```cpp
#include <Simple-Iterator/iterator_interface.hpp>

inline std::array<int, 10> globalArray;

struct MyContiguousIterator : public sl::itr::iterator_interface<MyContiguousIterator, std::contiguous_iterator_tag, int>
{
	int index = 0;
	MyContiguousIterator() = default;
	auto operator <=>(const MyContiguousIterator&) const = default;

	int& get() const
	{
		return globalArray[index];
	}

	void advance(std::ptrdiff_t distance)
	{
		index += distance;
	}

	std::ptrdiff_t distance(MyContiguousIterator other) const
	{
		return static_cast<std::ptrdiff_t>(index - other.index);
	}
};
```