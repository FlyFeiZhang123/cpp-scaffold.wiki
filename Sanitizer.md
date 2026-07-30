#include <cstdlib>
#include <cstring>
#include <iostream>
#include <thread>

// ═══════════════════════════════════════════════════════════
//  ASAN — 内存错误
// ═══════════════════════════════════════════════════════════

void asan_heap_overflow() {
    std::cout << "[ASAN] heap overflow...\n";
    int* p = new int[4];
    p[4] = 42;  // 越界写入
    delete[] p;
}

void asan_stack_overflow() {
    std::cout << "[ASAN] stack overflow...\n";
    int buf[4];
    buf[4] = 42;  // 栈越界
}

void asan_use_after_free() {
    std::cout << "[ASAN] use-after-free...\n";
    int* p = new int(42);
    delete p;
    *p = 10;  // 释放后使用
}

void asan_double_free() {
    std::cout << "[ASAN] double-free...\n";
    int* p = new int;
    delete p;
    delete p;  // 重复释放
}

void asan_memory_leak() {
    std::cout << "[ASAN] memory leak...\n";
    int* p = new int[100];
    (void)p;
    // 未释放
}

// ═══════════════════════════════════════════════════════════
//  TSAN — 数据竞争
// ═══════════════════════════════════════════════════════════

int g_counter = 0;

void tsan_data_race() {
    std::cout << "[TSAN] data race...\n";
    g_counter = 0;
    std::thread t1([] {
        for (int i = 0; i < 100000; ++i)
            ++g_counter;  // 无锁写入
    });
    std::thread t2([] {
        for (int i = 0; i < 100000; ++i)
            ++g_counter;  // 无锁写入
    });
    t1.join();
    t2.join();
    std::cout << "  counter = " << g_counter << " (should be 200000)\n";
}

// ═══════════════════════════════════════════════════════════
//  UBSAN — 未定义行为
// ═══════════════════════════════════════════════════════════

void ubsan_int_overflow() {
    std::cout << "[UBSAN] signed int overflow...\n";
    int x = 0x7FFFFFFF;  // INT_MAX
    x += 1;               // 有符号溢出 = UB
    std::cout << "  " << x << "\n";
}

void ubsan_shift() {
    std::cout << "[UBSAN] shift out of range...\n";
    int x = 1;
    x = x << 32;  // 移位数 32 >= int 位宽 → UB
    std::cout << "  " << x << "\n";
}

void ubsan_null_deref() {
    std::cout << "[UBSAN] null pointer deref...\n";
    int* p = nullptr;
    *p = 42;  // 空指针解引用
}

void ubsan_div_zero() {
    std::cout << "[UBSAN] division by zero...\n";
    volatile int a = 1, b = 0;
    int c = a / b;
    std::cout << "  " << c << "\n";
}

// ═══════════════════════════════════════════════════════════
//  main
// ═══════════════════════════════════════════════════════════

int main() {
    std::cout << "=== Sanitizer Test ===\n";
    std::cout << "选择测试: 1=ASAN-heap  2=ASAN-use-after-free  3=TSAN  4=UBSAN-overflow\n";
    std::cout << "输入编号: ";

    int choice;
    std::cin >> choice;

    switch (choice) {
    case 1: asan_heap_overflow();        break;
    case 2: asan_use_after_free();       break;
    case 3: asan_stack_overflow();       break;
    case 4: asan_double_free();          break;
    case 5: asan_memory_leak();          break;
    case 6: tsan_data_race();            break;
    case 7: ubsan_int_overflow();        break;
    case 8: ubsan_shift();               break;
    case 9: ubsan_null_deref();          break;
    case 10: ubsan_div_zero();           break;
    default:
        std::cout << "未知\n";
    }
    return 0;
}