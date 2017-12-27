`url = "https://movie.douban.com/subject"`

`p = re.compile(r"https://movie.douban.com/subject/\d+/")`

`match = p.match("https://movie.douban.com/subject/161312/")`

`print(match.group())`

匹配多个数字的正则：'\d+'
'^':匹配是以开头标识
'$':匹配是以结尾标识