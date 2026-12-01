``kokkos_realloc``
==================

.. role:: cpp(code)
    :language: cpp

ヘッダー ``<Kokkos_Core.hpp>`` に定義。

.. _MemorySpace: ../memory_spaces.html

.. |MemorySpace| replace:: ``MemorySpace``

指定されたメモリ領域を再割り当てします。この領域は、同じメモリ空間 |MemorySpace|_ 上で :cpp:func:`kokkos_malloc` または :cpp:func:`kokkos_realloc` によって事前に割り当てられており、かつ :cpp:func:`kokkos_free` でまだ解放されていない必要があります。そうでない場合、結果は未定義です。

.. warning::

   Kokkos の管理対象外であるメモリに対して、メモリの動作を操作する関数（例：memAdvise）を呼び出すと、未定義の動作を引き起こします。

説明
----

.. cpp:function:: template <class MemorySpace = Kokkos::DefaultExecutionSpace::memory_space> void* kokkos_realloc(void* ptr, size_t new_size);

  :tparam MemorySpace: ストレージ先をコントロールします。 省略された場合、デフォルトの実行領域のメモリ領域が使用されます (つまり、 ``Kokkos::DefaultExecutionSpace::memory_space``)。

  :param ptr: 再割り当てされるべきメモリ領域へのポインタ

  :param new_size: 新たなバイト数。

  :returns: 成功した場合、新たに割り当てられたメモリの先頭へのポインタを返します。メモリリークを避けるため、返されたポインタは :cpp:func:`kokkos_free` で解放する必要があり、元のポインタ ``ptr`` は無効化され、それへのアクセスは未定義動作となります（再割り当てがインプレースで行われた場合でも）。失敗した場合には、ヌルポインタを返します。元のポインタ ``ptr`` は有効なままですが、 :cpp:func:`kokkos_free` で解放する必要があるかもしれません。

  :throws: 失敗した場合、 :cpp:class:`Experimental::BadAlloc` （Kokkos 5.2 以降。 ``std::runtime_error`` から派生）、またはそれ以前のバージョンでは ``std::runtime_error`` をスローします。
