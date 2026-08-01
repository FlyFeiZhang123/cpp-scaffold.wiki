<!-- obsidian --><h1 data-heading="Sanitizer 测试用例">Sanitizer 测试用例</h1>
<p>一组可交互的 C++ 测试用例，覆盖 ASan / TSan / UBSan 四种常见错误类型。用于验证脚手架中 sanitizer 编译选项是否生效。</p>
<hr>
<h2 data-heading="使用方式">使用方式</h2>
<pre><code class="language-bash"># 打开 ASan
./my_build.bash asan
./build/app

# 打开 TSan
./my_build.bash tsan
setarch $(uname -m) -R ./build/app

# 打开 UBSan
./my_build.bash ubsan
./build/app

# 查看内存泄漏（需要 ASan）
ASAN_OPTIONS=detect_leaks=1 ./build/app
</code></pre>
<p>运行时按编号选择测试用例。</p>
<hr>
<h2 data-heading="测试用例">测试用例</h2>
<h3 data-heading="1. ASan — 堆越界写入">1. ASan — 堆越界写入</h3>
<pre><code class="language-cpp">int* p = new int[4];
p[4] = 42;  // 越界写入 → heap-buffer-overflow
delete[] p;
</code></pre>
<p><strong>预期输出：</strong> <code>heap-buffer-overflow</code> 错误，显示越界位置和调用栈。</p>
<hr>
<h3 data-heading="2. ASan — 栈越界">2. ASan — 栈越界</h3>
<pre><code class="language-cpp">int buf[4];
buf[4] = 42;  // 越界写入 → stack-buffer-overflow
</code></pre>
<p><strong>预期输出：</strong> <code>stack-buffer-overflow</code> 错误。</p>
<hr>
<h3 data-heading="3. ASan — 释放后使用 (Use-After-Free)">3. ASan — 释放后使用 (Use-After-Free)</h3>
<pre><code class="language-cpp">int* p = new int(42);
delete p;
*p = 10;  // 释放后写入 → heap-use-after-free
</code></pre>
<p><strong>预期输出：</strong> <code>heap-use-after-free</code> 错误，显示释放位置和非法访问位置。</p>
<hr>
<h3 data-heading="4. ASan — 重复释放 (Double-Free)">4. ASan — 重复释放 (Double-Free)</h3>
<pre><code class="language-cpp">int* p = new int;
delete p;
delete p;  // 重复释放
</code></pre>
<p><strong>预期输出：</strong> <code>attempting double-free</code> 错误。</p>
<hr>
<h3 data-heading="5. ASan — 内存泄漏 (Memory Leak)">5. ASan — 内存泄漏 (Memory Leak)</h3>
<pre><code class="language-cpp">int* p = new int[100];
// 未释放 → 程序退出时报告泄漏
</code></pre>
<p><strong>预期输出：</strong> 需设置环境变量 <code>ASAN_OPTIONS=detect_leaks=1</code>，程序退出时报告泄漏字节数和分配位置。</p>
<hr>
<h3 data-heading="6. TSan — 数据竞争 (Data Race)">6. TSan — 数据竞争 (Data Race)</h3>
<pre><code class="language-cpp">int g_counter = 0;

// 线程 1
for (int i = 0; i &#x3C; 100000; ++i) ++g_counter;

// 线程 2（无锁并发写入）
for (int i = 0; i &#x3C; 100000; ++i) ++g_counter;
</code></pre>
<p><strong>预期输出：</strong> <code>data race</code> 警告，显示冲突的读写位置和线程 ID。最终结果不等于 <code>200000</code>。</p>
<hr>
<h3 data-heading="7. UBSan — 有符号整数溢出">7. UBSan — 有符号整数溢出</h3>
<pre><code class="language-cpp">int x = 0x7FFFFFFF;  // INT_MAX
x += 1;               // 有符号溢出 → 未定义行为
</code></pre>
<p><strong>预期输出：</strong> <code>signed integer overflow</code> 错误。</p>
<hr>
<h3 data-heading="8. UBSan — 移位越界">8. UBSan — 移位越界</h3>
<pre><code class="language-cpp">int x = 1;
x = x &#x3C;&#x3C; 32;  // 移位数 >= int 位宽 → 未定义行为
</code></pre>
<p><strong>预期输出：</strong> <code>shift exponent 32 is too large</code> 错误。</p>
<hr>
<h3 data-heading="9. UBSan — 空指针解引用">9. UBSan — 空指针解引用</h3>
<pre><code class="language-cpp">int* p = nullptr;
*p = 42;  // 空指针写入 → 段错误
</code></pre>
<p><strong>预期输出：</strong> <code>null pointer</code> 错误或段错误，视编译选项而定。</p>
<hr>
<h3 data-heading="10. UBSan — 除零">10. UBSan — 除零</h3>
<pre><code class="language-cpp">int a = 1, b = 0;
int c = a / b;  // 除以零 → 未定义行为
</code></pre>
<p><strong>预期输出：</strong> 若 <code>-fsanitize=integer-divide-by-zero</code> 启用则报告，否则 SIGFPE 浮点异常。</p>
<hr>
<h2 data-heading="编译选项对照">编译选项对照</h2>

Sanitizer | 编译参数 | 运行时
-- | -- | --
ASan | -fsanitize=address -O1 | 直接运行
ASan + Leak | -fsanitize=address -O1 | ASAN_OPTIONS=detect_leaks=1
TSan | -fsanitize=thread -O1 | setarch $(uname -m) -R 关闭 ASLR
UBSan | -fsanitize=undefined | 直接运行


<hr>
<h2 data-heading="注意事项">注意事项</h2>
<ul>
<li><strong>ASan 和 TSan 互斥</strong>，无法同时开启（CMake 会报错）</li>
<li><strong>TSan 需要关闭 ASLR</strong>，否则线程地址空间不足，程序无法启动</li>
<li><strong>Release 构建</strong>默认关闭 sanitizer，建议用 Debug 模式</li>
<li><strong>Valgrind</strong> 也可检测部分问题（如泄漏、未初始化），但运行速度慢 20-50 倍，ASan 仅慢 2-3 倍</li>
</ul>