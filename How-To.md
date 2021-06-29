This pages shall provide a quick overview how to define your custom iterator. To do this, you have to inherit from iterator_interface and implement some methods yourself. All other boilerplate is done for you, depending on what you need. iterator_interface currently only aims to fulfill the requirements of the c++20 iterators, thus not all functions will be available; e.g. ``operator ->`` is no requirement of c++20 iterators, thus is it (ccurently) omitted. If you need it, just add it ;)

```cpp
struct MyInputIterator : public sl::itr::iterator_interface<MyInputIterator, std::input_iterator_tag, int>
{
	int index = 0;
	TestInputIterator() = default;

	int get() const
	{
		// what ever logic goes here...
		return current;
	}

	void increment()
	{
		++index ;
	}
};```