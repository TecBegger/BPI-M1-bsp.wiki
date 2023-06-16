# 启动代码
    
    第一行代码在 arch/arm/cpu/armv7/start.S
    bl	_main (这个函数在 arch/arm/lib/crt0.s)
    
通过代码段编译的方式可以确认 CONFIG_SPL_BUILD 这个宏是没有定义的。
    
board_init_f 函数在 common/board_f.c
重点关注 init_sequence_f结构体
先看看env是怎么来的，env/mmc.c 中间，CONFIG_ENV_OFFSET_REDUND没有定义。
include/configs/sunxi-common.h 中CONFIG_EXTRA_ENV_SETTINGS 定义了大量的系统环境变量

    
    //common/board_r.c
    board_init_r