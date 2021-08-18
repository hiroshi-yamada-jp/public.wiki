# GitHub Mark Down記法
- [GitHub Flavored Markdown Spec (英文)](https://github.github.com/gfm/)
- [markdown-cheatsheet.md](https://gist.github.com/mignonstyle/083c9e1651d7734f84c99b8cf49d57fa)
- Qiita:[Markdown記法 サンプル集](https://qiita.com/tbpgr/items/989c6badefff69377da7) 

## 記載例

### 表 
| 左揃え | 中央揃え | 右揃え |
|:---|:---:|---:|
| This       | This        | This         |
| column     | column      | column       |
| will       | will        | will         |

### 引用
> 引用文 
> 引用文
>> 多重引用文

### Pre(整形済テキスト)
<pre>
こちらの文は整形済テキスト
　　　改行無しでも改行可能
1. XXX
2. XXXX
  2.1 XXX
</pre>

### GFM:pre記法(バッククォート×3)
```python
def is_match(s: str, reg_ptn: str) -> bool:
    """　文字列が所定の正規表現にマッチングするかの確認

    Args:
        s (str): 検査対象の文字列
        reg_ptn (str): 検査用のpython正規表現文字列 (Ex = r'^X[a-zA-Z]{1}[0-9]{4}$')

    Returns:
        bool: True: match / False: not match
    """

    reg = re.compile(reg_ptn)
    result = reg.match(s) is not None
    # print (f"is_match(s={s},reg_ptn= {reg_ptn}),Result={result},type(reg_ptn)={type(reg)}")
    return result
```
