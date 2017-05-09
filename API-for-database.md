## Get user information  
call the `getUserInfo` function and get the return list  
`[name, email, phone, score] SQLProvider.getUserInfo(userID)` 
## Update user information  
to modify the user infomation through useID, call the `updateUserInfo` function and get the bool value return  
`bool SQLProvider.updateUserInfo(userID, userName, phoneNum)`  
## Fetch EBook list with some constraints  
call the `filterEbook` function and get the return list  
you should notice that, page means get book with page_num >= page  
the return is a list of suitable EBookID with sorted by DESC  
`[...] SQLProvider.filterEbook(name="",catagory="",sortby="EBookID",score_low=0,score_high=1000,page=0)`    
## Get EBook infomation  
call the `getEBookInfo` function and get return list  
`[name, type, author] SQLProvider.getEBookInfo(EBookID)`  
Note: Some required information like `img_url`, `score`, `create_time`, `update_time` are not included. 
## Update EBook information  
get information about a book from it's ID, call the `updateEBookInfo` and get the bool value return  
`bool SQLProvider.updateEBookInfo(EBookID, name, type, notes)`  
