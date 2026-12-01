``kokkos_free``
===============

.. role:: cpp(code)
    :language: cpp

ヘッダー ``<Kokkos_Core.hpp>`` に定義

指定されたメモリ空間 ``MemorySpace`` 上で、:cpp:func:`kokkos_malloc` または :cpp:func:`kokkos_realloc` によって以前に割り当てられた領域を解除します。

``ptr`` がヌルポインタの場合、この関数は何も行いません。

説明
----

.. cpp:function:: template <class MemorySpace = Kokkos::DefaultExecutionSpace::memory_space> void kokkos_free(void* ptr);

    :tparam MemorySpace: 保存先を制御します。省略された場合、デフォルトの実行空間のメモリ空間が使用されます（つまり、 ``Kokkos::DefaultExecutionSpace::memory_space`` です）。

    :param ptr: 指定されたメモリ空間上で割り当て解除するメモリへのポインタ。

    :returns: （なし）

    :throws: 解除に失敗した場合、 ``std::runtime_error`` をスローします。