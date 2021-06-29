This wiki shall provide a quick overview how to define your custom iterator. To do this, you have to inherit from iterator_interface and implement some methods yourself. All other boilerplate is done for you, depending on what you need. iterator_interface currently only aims to fulfill the requirements of the c++20 iterators.

For more in depth details look at the sub-pages.

Please note, that custom types highly profit if their provided functions are declared as constexpr and/or noexcept.