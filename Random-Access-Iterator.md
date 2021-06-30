## Requirements
Your Random-Access-Iterators must fullfil all requirements of [Bidirectional-Iterator](Bidirectional-Iterator) but must also implement the following functions.
```cpp
void advance(difference_type distance);
```
This function should advance the state by the given distance (both directions are possible).  
**Note:** By declaring this function, you also receive the possibility to omit ``decrement()`` and/or ``increment()``. If this is done, ``iterator_interface`` will invoke ``advance(1)`` and ``advance(-1)`` instead when pre- or post-incrementing/decrementing.

```cpp
difference_type distance(const MyIteratorType&) const;
```
This function should return the actual step difference between both objects.

## Full-Example
```cpp
#include <Simple-Iterator/iterator_interface.hpp>

inline std::array<int, 10> globalArray;

struct MyRandomAccessIterator : public sl::itr::iterator_interface<MyRandomAccessIterator , std::random_access_iterator_tag, int>
{
	int index = 0;
	MyRandomAccessIterator () = default;
	auto operator <=>(const MyRandomAccessIterator&) const = default;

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
		index += static_cast<int>(distance);
	}

	std::ptrdiff_t distance(MyRandomAccessIterator other) const
	{
		return static_cast<std::ptrdiff_t>(index - other.index);
	}
};
```

## Minimal Example
```cpp
#include <Simple-Iterator/iterator_interface.hpp>

inline std::array<int, 10> globalArray;

struct MyRandomAccessIterator : public sl::itr::iterator_interface<MyRandomAccessIterator , std::random_access_iterator_tag, int>
{
	int index = 0;
	MyRandomAccessIterator () = default;
	auto operator <=>(const MyRandomAccessIterator&) const = default;

	int& get() const
	{
		return globalArray[index];
	}

	void advance(std::ptrdiff_t distance)
	{
		index += static_cast<int>(distance);
	}

	std::ptrdiff_t distance(MyRandomAccessIterator other) const
	{
		return static_cast<std::ptrdiff_t>(index - other.index);
	}
};
```