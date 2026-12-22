既知の問題
##########

.. role:: cpp(code)
    :language: cpp

``Windows.h`` ヘッダー
======================

Windows で Kokkos を使用する場合、プログラムやライブラリが `windows.h` を含む場合があります。なぜなら、このヘッダーは、事前に `NOMINMAX` が定義されなければ、`min` と `max` という名前の2つのマクロを定義するため、問題を含みます。プリプロセッサはソースコード内の文字列をマクロで置換するため、解釈不能な結果となり、コンパイルは失敗に終わります。したがって、ヘッダーファイル `Kokkos_Core.hpp` はこれらのマクロに対して保護されており、つまりそれらはヘッダーファイルの先頭では未定義であり、末尾で再定義されるということです。`Kokkos_Core.hpp` 内の定義はマクロに対して保護されていますが、外部のコードは保護されていません。 したがって、定義されるマクロへの対応として、コンパイルラインで、`-DNOMINMAX` または `/DNOMINMAX` を定義する（推奨）ことによる、あるいは `min` または `max` を含む名前に `()` を付けることによるかは、ユーザー次第です。

CUDA
====

- 一部の MPI バージョンまたはレガシー NVIDIA GPU を使用する場合、Kokkos（バージョン4.2から4.4）の `CudaSpace` に対するデフォルトの割り当てメカニズムが問題を引き起こす可能性があります。例えば、MPI は不正なメモリアクセスでクラッシュする可能性があり、Kokkos の初期化では次のようなエラーが報告される場合があります:

  .. code-block::

     terminate called after throwing an instance of 'Kokkos::Experimental::CudaRawMemoryAllocationFailure'

  以下の CMake 引数を追加することで、非同期メモリ割り当てを無効にできます:

  .. code-block::

     -DKokkos_ENABLE_IMPL_CUDA_MALLOC_ASYNC=OFF

このポリシーを無効化することが、特に UCX のような低レベル層において、一部の MPI 実装を機能させるのに役立つ理由は何かについての技術的に説明すると、それは部分的には、 `cudaMallocAsync` が、 `cudaMemPool_t` を使用しており、デフォルトのメモリプールは調整なしではプロセス間通信（IPC）をサポートしないことに起因しています。 (https://developer.nvidia.com/blog/using-cuda-stream-ordered-memory-allocator-part-2/#interprocess_communication_support)。ユーザーは、IPC を適切にサポートするためにデフォルトのメモリプールを設定する必要があります (https://developer.nvidia.com/blog/using-cuda-stream-ordered-memory-allocator-part-2/#library_composability)。

  そのため、バージョン4.5からは、Kokkosのデフォルト動作では、予防上 `cudaMallocAsync` を無効にします。

- CUDA 11.0 から 11.2 は、 glibc 2.34 の librt スタブと互換性がありません。そのイシューは、CMakeパッケージが librt とのリンクをどのように処理するかに関連しています。詳細については、イシュー `#7512 <https://github.com/kokkos/kokkos/issues/7512>`_ をご覧ください。

- Microsoft Visual Studio と Cuda バックエンドを有効化した状態で、Kokkos を利用するアプリケーションを構築するには、CMake 言語機能の使用が必要です。 :ref:`keywords_enable_backend_specific_options` を参照してください。

- `Cuda` バックエンドを有効にした状態で `clang` バージョン 17 および 18 を使用すると、`__float128` に関連するコンパイルエラーが発生します。これは libstdc++ の `<limits>` 内の定義に起因します。詳細については `llvm/llvm-project#83918 <https://github.com/llvm/llvm-project/pull/83918>`_ およびリンクされている issue を参照してください。

HIP
===

-  `HIPManagedSpace` を使用する場合、以下の条件下では、 メモリは CPU と GPU の間を移動します:
   - ハードウェアがそれをサポートする場合
   - カーネルが、ページ移行をサポートするようにコンパイルされた場合
   - 環境変数 `HSA_XNACK` が 1 に設定されている場合。

   より詳細な説明については、 `here <https://docs.olcf.ornl.gov/systems/frontier_user_guide.html#enabling-gpu-page-migration>`_ を参照してください。

- HIP および gcc 8間の互換性の問題。 以下のエラーに遭遇する可能性があります:

  .. code-block::

     error: reference to __host__ function 'operator new' in __host__ __device__ function

  gcc 7, 9, 以降では、この問題は発生していません。

- gfx10+ または gfx11+ アーキテクチャ向けにコンパイルする場合、amd コンパイラが不正な命令を生成する可能性があります (https://github.com/ROCm/ROCm/issues/5826)。
  回避策として、``-O0`` 最適化フラグを ``-Og`` に置き換えることができます。これは ``DCMAKE_CXX_FLAGS_DEBUG="-Og -g"`` で設定できます (https://rocm.docs.amd.com/en/7.11.0-preview/about/release-notes.html#clang-illegal-instruction-error-on-radeon-gpus)。

NextSilicon
===========

- NextSilicon バックエンドは現在 ``CMAKE_BUILD_TYPE=RelWithDebInfo`` を必要とします。
  Kokkos およびアクセラレータへオフロードされるコードを含むすべての翻訳単位は、
  このビルドタイプでコンパイルする必要があります。通常、これには Kokkos のインストールと
  アプリケーションのすべてのオブジェクトが含まれます。

- NextSilicon バックエンドは、デバイスコードでの ``long double`` をサポートしていません。
  ``long double`` はホストコードでは引き続きサポートされますが、オフロード用にコンパイルされる
  コードでこれを使用するアプリケーションは、正しくコンパイルまたは実行できない場合があります。

  ``long double`` に関連する警告が表示され、実際にはデバイスコードで ``long double`` を
  使用していない場合は、さらに以下を指定できます。

  .. code-block:: sh

     -DCMAKE_CXX_FLAGS="-Wno-ns-unsupported-type"

  このオプションはそれらの警告を抑制しますが、アプリケーションがデバイスコードで
  ``long double`` を使用している場合は、依然としてエラーが発生する可能性があります。

SYCL
====

- デバッグシンボル付きでコンパイルすると、次のようなコンパイルエラーが発生する場合があります

  .. code-block:: console

     /usr/lib/../lib64/crti.o: in function `_init':
     /home/abuild/rpmbuild/BUILD/glibc-2.31/csu/../sysdeps/x86_64/crti.S:68:(.init+0x7): relocation truncated to fit: R_X86_64_REX_GOTPCRELX against undefined symbol `__gmon_start__'
     /tmp/icpx-7201809d34/KokkosKernels_EagerInitialize-d3f517.o: in function `KokkosKernels::eager_initialize()':
     /tmp/Trilinos/packages/kokkos-kernels/common/src/KokkosKernels_EagerInitialize.cpp:33:(.text+0x34): relocation truncated to fit: R_X86_64_REX_GOTPCRELX against symbol `typeinfo for std::runtime_error@@GLIBCXX_3.4' defined in .data.rel.ro section in /opt/aurora/24.347.0/spack/unified/0.9.2/install/linux-sles15-x86_64/gcc-13.3.0/gcc-13.3.0-4enwbrb/lib/gcc/x86_64-pc-linux-gnu/13.3.0/../../../../lib64/libstdc++.so
     /tmp/Trilinos/packages/kokkos-kernels/common/src/KokkosKernels_EagerInitialize.cpp:33:(.text+0x3b): relocation truncated to fit: R_X86_64_REX_GOTPCRELX against symbol `std::runtime_error::~runtime_error()@@GLIBCXX_3.4' defined in .text section in /opt/aurora/24.347.0/spack/unified/0.9.2/install/linux-sles15-x86_64/gcc-13.3.0/gcc-13.3.0-4enwbrb/lib/gcc/x86_64-pc-linux-gnu/13.3.0/../../../../lib64/libstdc++.so
     /tmp/icpx-7201809d34/KokkosKernels_EagerInitialize-d3f517.o: in function `sycl::_V1::detail::(anonymous namespace)::__sycl_device_global_registration::__sycl_device_global_registration()':
     /tmp/icpx-f67500da4c/KokkosKernels_EagerInitialize-footer-f7ef7c.h:6:(.text.startup+0x4): relocation truncated to fit: R_X86_64_PC32 against `.bss'
     /tmp/icpx-7201809d34/KokkosKernels_EagerInitialize-d3f517.o: in function `std::_Rb_tree_header::_Rb_tree_header()':
     /opt/aurora/24.347.0/spack/unified/0.9.2/install/linux-sles15-x86_64/gcc-13.3.0/gcc-13.3.0-4enwbrb/lib/gcc/x86_64-pc-linux-gnu/13.3.0/../../../../include/c++/13.3.0/bits/stl_tree.h:175:(.text.startup+0x29): relocation truncated to fit: R_X86_64_PC32 against `.bss'
     /opt/aurora/24.347.0/spack/unified/0.9.2/install/linux-sles15-x86_64/gcc-13.3.0/gcc-13.3.0-4enwbrb/lib/gcc/x86_64-pc-linux-gnu/13.3.0/../../../../include/c++/13.3.0/bits/stl_tree.h:210:(.text.startup+0x54): additional relocation overflows omitted from the output
     packages/kokkos-kernels/libkokkoskernels.so.16.2.0: PC-relative offset overflow in PLT entry for `_ZN10KokkosBlas4Impl15Nrm2_MV_FunctorIN6Kokkos4SYCLENS2_4ViewIPdJNS2_18SYCLDeviceUSMSpaceEEEENS4_IPPKdJNS2_10LayoutLeftENS2_6DeviceIS3_S6_EENS2_12MemoryTraitsILj1EEEEEElED2Ev'

  これは、それぞれのターゲットのリンク行に ``-flink-huge-device-code`` を追加することで修正されます。https://www.intel.com/content/www/us/en/docs/dpcpp-cpp-compiler/developer-guide-reference/2025-2/flink-huge-device-code.html も参照してください。例えば、

  .. code-block:: console
    
     cmake -D CMAKE_EXE_LINKER_FLAGS="-fsycl -flink-huge-device-code"

  実行ファイルの場合です。

- Kokkosアルゴリズムのいくつかの関数は、oneDPL のようなサードパーティによるライブラリを使用しています。これらを使用する場合、Kokkos はカーネル起動を制御しませんので、ユーザーは、コンパイラエラーを回避するために、TPLに渡されるすべての引数が sycl::is_device_copyable トレイトを満たしていることを確認する必要があります。これは特に、Kokkos 4.7以前のバージョンおよび oneDPL 2022.8.0 以前のバージョンで、 Kokkos::sort と共に使用される比較関数に当てはまります。例えば、Kokkos::Viewsの代わりに生のポインタを使用するなど、各パラメータが単純にコピー可能であることを確認することを、最も推奨します。それが不可能な場合で、oneDPLのバージョンが少なくとも、2022.8.0 であるならば、sycl::is_device_copyable を特化させることで、別の回避策を提供できます。

  .. code-block:: cpp

     MyComparator my_comparator;
     Kokkos::sort(exec, values, my_comparator);

  以下と同様のエラーを発生させます

  .. code-block:: console

     /usr/bin/compiler/../../include/sycl/types.hpp:2572:17: error: static assertion failed due to requirement 'is_device_copyable_v<(lambda at /usr/include/oneapi/dpl/pstl/hetero/dpcpp/parallel_backend_sycl.h:1816:20)> || detail::IsDeprecatedDeviceCopyable<(lambda at /usr/include/oneapi/dpl/pstl/hetero/dpcpp/parallel_backend_sycl.h:1816:20), void>::value': 特定の型は、コピー可能なデバイスではありません
      2572 |   static_assert(is_device_copyable_v<FieldT> ||
           |                 ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
      2573 |                     detail::IsDeprecatedDeviceCopyable<FieldT>::value,
           |                     ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
      /usr/bin/compiler/../../include/sycl/types.hpp:2605:7: note: テンプレートクラスのインスタンス化において 'sycl::detail::CheckFieldsAreDeviceCopyable<(lambda at /usr/include/oneapi/dpl/pstl/hetero/dpcpp/parallel_backend_sycl.h:1578:83), 4>' ここでリクエスト
      2605 |     : CheckFieldsAreDeviceCopyable<FuncT, __builtin_num_fields(FuncT)>,
           |       ^
     /usr/bin/compiler/../../include/sycl/types.hpp:2613:7: note: テンプレートクラスのインスタンス化において 'sycl::detail::CheckDeviceCopyable<(lambda at /usr/include/oneapi/dpl/pstl/hetero/dpcpp/parallel_backend_sycl.h:1578:83)>' ここでリクエスト
      2613 |     : CheckDeviceCopyable<KernelType> {};
           |       ^
     /usr/bin/compiler/../../include/sycl/handler.hpp:1652:5: note: テンプレートクラスのインスタンス化において 'sycl::detail::CheckDeviceCopyable<sycl::detail::RoundedRangeKernel<sycl::item<1, true>, 1, (lambda at /usr/include/oneapi/dpl/pstl/hetero/dpcpp/parallel_backend_sycl.h:1578:83)>>' ここでリクエスト
      1652 |     detail::CheckDeviceCopyable<KernelType>();
           |     ^
     /usr/bin/compiler/../../include/sycl/handler.hpp:1694:5: note: 関数テンプレート特殊化のインスタンス化において 'sycl::handler::unpack<sycl::detail::RoundedRangeKernel<sycl::item<1, true>, 1, (lambda at /usr/include/oneapi/dpl/pstl/hetero/dpcpp/parallel_backend_sycl.h:1578:83)>, sycl::detail::RoundedRangeKernel<sycl::item<1, true>, 1, (lambda at /usr/include/oneapi/dpl/pstl/hetero/dpcpp/parallel_backend_sycl.h:1578:83)>, sycl::ext::oneapi::experimental::properties<std::tuple<>>, false, (lambda at /usr/bin/compiler/../../include/sycl/handler.hpp:1697:21)>' ここでリクエスト
      1694 |     unpack<KernelName, KernelType, PropertiesT,
           |     ^
     /usr/bin/compiler/../../include/sycl/handler.hpp:1293:7: note: 関数テンプレート特殊化のインスタンス化において 'sycl::handler::kernel_parallel_for_wrapper<sycl::detail::RoundedRangeKernel<sycl::item<1, true>, 1, (lambda at /usr/include/oneapi/dpl/pstl/hetero/dpcpp/parallel_backend_sycl.h:1578:83)>, sycl::item<1, true>, sycl::detail::RoundedRangeKernel<sycl::item<1, true>, 1, (lambda at /usr/include/oneapi/dpl/pstl/hetero/dpcpp/parallel_backend_sycl.h:1578:83)>, sycl::ext::oneapi::experimental::properties<std::tuple<>>>' ここでリクエスト
      1293 |       kernel_parallel_for_wrapper<KName, TransformedArgType, decltype(Wrapper),
           |       ^
     /usr/bin/compiler/../../include/sycl/handler.hpp:2332:5: note: (バックトレースの中にある7コンテクストをスキップ;すべてを参照するには、-ftemplate-backtrace-limit=0 を使ってください)
      2332 |     parallel_for_lambda_impl<KernelName, KernelType, 1, PropertiesT>(
           |     ^
     [...]

  以下で修正できます

  .. code-block:: cpp

    struct sycl::is_device_copyable<MyComparator>
      : std::true_type {};

.. _known-issues-sycl-abort:

- SYCL バックエンドで並列領域から :cpp:func:`abort` を呼び出し、かつ ``NDEBUG`` が定義されている場合、この関数は異常終了を **引き起こしません**。その代わり、標準出力ストリームに出力を行い、プログラムの実行を継続します。``NDEBUG`` は通常、``CMake`` の ``RelWithDebInfo`` および ``Release`` ビルドタイプでは定義されますが、``Debug`` では定義されないことに注意してください。

HIP を使用した Cray Clang
=========================

Cray Clang で HIP バックエンド向けにコンパイルすると、Kokkos のリダクションに対して誤ったコードが生成される場合があります。
これは Cray Clang 19 および 20 で確認されています（issue `#9476 <https://github.com/kokkos/kokkos/issues/9476>`_\ を参照）。
この問題が実際に Cray の拡張機能に起因するかどうかを確認するには、コンパイラフラグに ``-fno-cray`` を追加して、ベースとなる Clang/LLVM の挙動にフォールバックできます。
HPE Cray Programming Environment のサポートは終息に近づいています。この `HPE community post <https://community.hpe.com/t5/high-performance-computing/when-software-moves-faster-than-supercomputers/td-p/7271549>`_\ を参照してください。
別のコンパイラに切り替えられる場合は、代わりに ``hipcc`` でビルドすることをお勧めします。

数学関数
========

-  using ディレクティブと数学関数の互換性問題:

.. code-block:: cpp

    #include <Kokkos_Core.hpp>
    
    using namespace Kokkos;  // using ディレクティブを回避

    KOKKOS_FUNCTION void do_math() {
      auto sqrt5 = sqrt(5);  // error: ambiguous ::sqrt or Kokkos::sqrt?
    }

.. _Compatibility: ./ProgrammingGuide/Compatibility.html

.. |Compatibility| replace:: Kokkos compatibility guidelines

using ディレクティブ   ``using namespace Kokkos;`` の使用は、大いに避けるべきです(
|Compatibility|_ 参照) 。 数学関数への修飾子なしの呼び出しが存在する場合、コンパイルエラーが発生するからです。代わりに、  ローカルスコープでは、明示的な修飾子 ``Kokkos::sqrt`` または、using宣言 ``using Kokkos::sqrt;`` を選択してください。

数学定数と数値特性
==================

- デバイスコード内で数学定数や数値特性を参照渡ししたり、そのアドレスを取得したりすることは避けてください。一部のツールチェーンではサポートされていないため、移植性がありません。

.. code-block:: cpp

    #include <Kokkos_Core.hpp>

    KOKKOS_FUNCTION void do_math() {
      // 複合コンストラクタは、スカラー引数を参照渡しで受け取ります！
      Kokkos::complex z1(Kokkos::numbers::pi);
      // エラー: 識別子 "Kokkos::numbers::pi" は、 デバイスコード内で未定義です

      // 1*pi と +pi は一時的なものです
      Kokkos::complex z2(1 * Kokkos::numbers::pi);  // OK
      Kokkos::complex z2b(+Kokkos::numbers::pi);    // OK

      // ローカル変数にコピー
      auto pi = Kokkos::numbers::pi;
      Kokkos::complex z3(pi);  // OK
    }

同じことが数値特性にも当てはまります。例えば ``Kokkos::infinity_v<float>`` です。
