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
`bool SQLProvider.updateEBookInfo(EBookID, name, type, score)`  

# Needed
## Get EBook infomation 
**Return Data**

| name          | type    |
|---------------|---------|
| bookname      | string  |
| booktype      | string  | 
| booknotes     | string  |
| score         | integer |
| rate          | float   |
| download_times| integer |
| author        | string  |
| img_url       | string  |
| uploader      | string  |
| created_at    | string  |
| updated_at    | string  |

SQL API:  
getEBookInfo(EBookID) will return a List contain the above data in order   

## Fetch EBook list with some constraints 
**Return List Should Contain**

| name         | type    |
|--------------|---------|
| bookname     | string  |
| score        | integer |
| bookid       | string  |
| img_url      | string  |
| uploader     | string  |
| created_at   | string  |
| updated_at   | string  |

SQL API:
getEBookInfo2(EBookID) will return a List contain the above data in order   

## API for modify attributes about EBook  
| attribute    | api function |
|--------------|--------------|
| bookname     | modifyEBookName(EBookID, string)|
| booktype      | modifyEBookType(EBookID, string)| 
| booknotes     | modifyEBookNotes(EBookID, string)|
| score        | modifyEBookScore(EBookID, int)|
| rate          | modifyEBookRate(EBookID, float)|
| download_times| modifyEBookDlTimes(EBookID, int)|
| author        | modifyEBookAuthor(EBookID, string)|
| img_url      | modifyEBookURL(EBookID, string)|
| uploader     | modifyEBookUploader(EBookID, string)|
| created_at   | modifyEBookCreateTime(EBookID, string)|
| updated_at   | modifyEBookUpdateTime(EBookID, string)|

All these api function receive two parameters, the first is EBookID and the second is the attribute value to modified to.  
All these api funtion will return true when they finished, however there is no exception handle now.   
 
# New API Needed
call the `userPurchasEBook` function:                                                                 
(1)add the EBook to the purchased list of user                                            
(2)the `download_times` of the EBook ++                                                           
(3)the `score` of the user -= EBookScore                                
`bool SQLProvider.userPurchasEBook(email, EBookID, EBookScore)`  

call the `userEBookAccess` function and check whether the EBook is int the purchased list of user                                 
`bool SQLProvider.userEBookAccess(email, EBookID)` 

call the `GetEBookFilename` function and return the filename of the EBook according to the EBookID.                     
`filename SQLProvider.GetEBookFilename(EBookID)` 