This week, I looked into the Tiny C Compiler's structure, and attempted to find 2 specific things: an ideal place to inject the backdoor, and a signature that could be used to identify the TinyCC source code, so that if I'm compiling it, I can inject the backdoor if missing. This proved difficult, due in no small part to my inexperience with C.
Before this week, the most complex C program I've written was the C implementation for `colortest`, a personal hobby project where I reimplement the same program in as many languages as possible. The program itself is very basic - if I can print to the standard output, and implement a C-style `for` loop, I have enough of an understanding to implement `colortest`.

My explicit goals were to do the following:

1. Find the signature that can be used to identify `tcc`.
2. Identify an ideal place to inject the backdoor into `tcc`, such that it perpetuates itself.

Both of the goals were solved with the following function:

```c
ST_FUNC int tccgen_compile(TCCState *s1)
{
    cur_text_section = NULL;
    funcname = "";
    anon_sym = SYM_FIRST_ANOM;
    section_sym = 0;
    const_wanted = 0;
    nocode_wanted = 0x80000000;
    local_scope = 0;

    tcc_debug_start(s1);
#ifdef TCC_TARGET_ARM
    arm_init(s1);
#endif
#ifdef INC_DEBUG
    printf("%s: **** new file\n", file->filename);
#endif
    parse_flags = PARSE_FLAG_PREPROCESS | PARSE_FLAG_TOK_NUM | PARSE_FLAG_TOK_STR;
    next();
    decl(VT_CONST);
    gen_inline_functions(s1);
    check_vstack();
    /* end of translation unit info */
    tcc_debug_end(s1);
    return 0;
}

```

When attempting to think through the ideal injection point, it occured to me that the injection point should be inside of the signature, as that would solve the challenge of injecting it only if it was not already injected - if the signature is unchanged, it was not injected, so if it's injected, the signature is no longer present, so it won't inject duplicates of itself. This function is the perfect choice for that.
