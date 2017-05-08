# Fetch the currently logged in user  
call the getUserInfo function and get the return list  
[name, email, phone] SQLProvider.getUserInfo(userID)  
# Update user information  
call the updateUserInfo function and get the bool value return  
bool SQLProvider.updateUserInfo(userID, userName, phoneNum)  
# Fetch EBook list with some constraints  
call the filterEbook function and get the return list  
[...] SQLProvider.filterEbook(name=na,catagory=ca,sortby=so,score_low=sc,score_high=se,page=pa)    
# Get EBook info  
call the getEBookInfo function and get return list  
[name, type, notes] SQLProvider.getEBookInfo(EBookID)  
# Update an EBook  
call the updateEBookInfo and get the bool value return  
bool SQLProvider.updateEBookInfo(EBookID, name, type, notes)  
