### 参考
+ 
+ 
+ 

### コンパイラにC言語文脈で解析することを伝える
+ コンパイル後の関数名がC++特有のマングル化されない.
+ 関数名が修飾なしの定義名と同じになる.
```
#if defined(__cplusplus)
extern "C"
{
#endif

// DllのExport関数定義
....

#if defined(__cplusplus)
}
#endif
```
