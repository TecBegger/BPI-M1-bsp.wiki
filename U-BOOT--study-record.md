# 启动代码
    
    第一行代码在 arch/arm/cpu/armv7/start.S
    bl	_main (这个函数在 arch/arm/lib/crt0.s)
    CONFIG_SPL_STACK 和 CONFIG_SYS_INIT_SP_ADDR 要关注，可能系统出异常是这里配置出错
    
    //common/board_r.c
    board_init_r