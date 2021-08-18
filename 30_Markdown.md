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
```
　class Hoge
　  def hoge
　    print 'hoge'
　  end
　end
```
