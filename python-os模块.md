导入模块：`import os`

查看当前所在路径：`os.getcwd()`

列举目录下的所有文件：`os.listdir(path)`

返回path的绝对路径:`os.path.abspath(path)`

文件或文件夹的大小，若是文件夹返回0:`os.path.getsize(path)`

文件或文件夹是否存在，返回True 或 False。:` os.path.exists(path)`

path路径下的文件是否存在： `os.path.isfile(path)`  如果是在当前目录下，就可以直接输入文件名

path是要移除的文件路径： `os.remove(path)`