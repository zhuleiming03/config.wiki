#### 路径
> 相对路径 ../（父目录）&ensp;./ （当前目录）  
> 绝对路径 /hmoe（以 / 开头）
#### cd 切换目录  
> cd [路径] eg：cd home
#### li 列出目录
> -a：all，查看全部文件，包含隐藏文件  
> -l：列出所有的文件，包含文件的属性和权限，不含隐藏文件
#### pwd 显示当前所在的目录  
#### mkdir 创建目录
> -p：递归创建多级目录 eg：mkdir -p one/two/three
#### rmdir 移除空目录
> -p：循环删除目录 eg: rmdir -p one/two/three
#### cp 复制目录
> cp [被复制目录或文件] [目标目录] eg: cp javafx-src.zip ../zlm
#### rm 移除目录或文件
> -f 忽略不存在的文件，不会出现警告，强制删除！  
> -r 递归删除目录   
> -i 删除询问是否删除 eg：rm -i [目标目录或文件]
#### mv 移动文件或目录 
> mv [被移动目录或文件] [目标目录] eg: mv javafx-src.zip zlm   
> mv [被移动目录或文件] [新的目录名或文件名] eg: mv javafx-src.zip 123.zip      
> -f 强制移动   
> -u 只替换已经更新过的文件