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
 
# New API Provided
modifyUserScore(Mail, newScore)  
~~addUserRBook(Mail, EBookID)~~  
~~checkUserEBook(Mail, EBookID)~~  
getEBookFileName(EBookID)  

removeUser(id)  
Description: `id` is a email address that a user use when register the account.


# TmpUser Table
This table is used to store information of user which had ready submit register request but haven't click the verify link yet.  

| name           | type    |
|----------------|---------|
| vid            | string  |
| id             | string  |
| username       | string  |
| password_hash  | string  |
| register_time  | int     |



## Add a new tmp user  
`void add_temp_user(vid,info_list)`  
`info_list` contains `[id,username,password_hash,reigster_time]`  
`vid`: generated randomly and should be primitive key in database  
`register_time`: a int that records the time user send register request  

## Get a tmp user
`[id,username,password_hash,reigster_time] get_temp_user(vid)`  
Select a user from TmpUserTable by vid, return None if non-existence 

## Validate a tmp user  
`validate_temp_user(vid)`  
Delete this vid with its related information from `TmpUserTable`

# New Table API required in 2017/06/16  
Notice: Each table may contain duplicate user_id or book_id.  
API Explanation:  
add: add a row in table with user_id and book_id  
return: true if succeed  
check: check the existence of row in table with user_id and book_id  
return: true if exists  
delete: delete a row in table with user_id and book_id    
return: true if succeed  
get: get all book_id whose user_id matched required book_id  
return: list  
## Table for User Purchased List  
add_user_purchased_EBook(user_id, book_id)  
check_user_purchased_EBook(user_id, book_id)  
delete_user_purchased_EBook(user_id, book_id)  
get_user_purchased_EBook_list(user_id)  


## Table for User Favored List  
add_user_favored_EBook(user_id, book_id)    
check_user_favored_EBook(user_id, book_id)  
delete_user_favored_EBook(user_id, book_id)  
get_user_favored_EBook_list(user_id)  

## Table for User Uploaded List  
add_user_uploaded_EBook(user_id, book_id)  
check_user_uploaded_EBook(user_id, book_id)  
delete_user_uploaded_EBook(user_id, book_id)  
get_user_uploaded_EBook_list(user_id)  

## Table for EBook filename & stored name  
add_EBook_FileStoredName(EBookID, filename, storedname)  
delete_EBook_FileStoredName(self,EBookID)  
get_EBook_FileStoredName(self, EBookID)  

## Attention  
Some value returned from database have redundant spaces, it is recommended to remove them in database API.  

## Table for User Database  
Origin API:  
`bool set_password(self, id, username, password_hash)`  
New API:
`bool set_password(self, id, password_hash)`  
`bool set_username(self, id, username)`  
Attention: New APIs should use UPDATE word in SQL  

## Table for EBook Database  
Add a ebook into database with information  
`add_ebook(id ,url,name,score,rate,download_times,description, author,category,img_url,uploader,created_time,updated_time)`  
Delete a ebook via its id  
`delete_ebook(id)`  
delete_user_favored_ebookid(book_id)  
delete_user_uploaded_ebookid(book_id)  
delete_user_purchased_ebookid(book_id)  










