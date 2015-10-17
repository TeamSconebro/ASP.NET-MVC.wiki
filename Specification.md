## Teamwork Project ASP.NET-MVC

#### Design and implement a photo contest site.

### Contest
Id   
Title   
Description  
StartDate    
StrategiesMixId     
ICollection of Picture    
ContestState - active, past       

### Picture
Id   
Title   
Picture ?? Base64   
UploadDate     
Votes  
ContestId     

### StrategiesMix
Id
Reaward   
Voting   
Participation   
Deadline      
ContestId      

### User 
Id      
Username   
Role    
ICollection of Contest     

### ClosedContest
Id    
ICollection of UserId    

***

## Home Page -> /Home

Main Menu ->    
Active Contests Column -> every block has Title, Description..., Deadline Date      
(Contests are order by StartDate, Descending),      
onclick at the block -> link to /Contest/Details         
Archieve Contests Column -> the same like Active Contests Column      
Footer ->    
***
## Contest Details Page -> /Contest/Details
Main Menu ->       
Title         
Description(Full)       
Deadline Date        
Right column -> if User is logged in AND is Owner -> buttons Edit, Dismiss, Finalize           
-> if User is logged in AND is participant -> button Upload Picture         
-> if User is logged in AND Open Contest -> button Upload Picture      
-> if User is logged in AND is not participant(Close Contest)-> no buttons      
-> if Admin is logged in -> buttons ?? Delete Picture, Ban User          
Columns(3 or 2) with Pictures -> every picture has         
-> if User is logged in AND (is participant OR Open Contest) -> button +(vote)        
-> if (User is logged in AND is Owner) OR is Admin -> button X(delete)        
--- Pagination ---         
Footer ->        
***
### Create Contest Page -> /Contest/Create       
Main Menu ->        
Title -> TextBox        
Description ->    TextArea         
Reward -> SelectList ->        
Voting -> SelectList -> Open, Close         
Participation -> SelectList -> Open, Close          
-> if is Close -> display: MultiSelect with Users to participate          
Deadline -> SelectList -> byTime, byParticipants        
-> if byTime -> display: DateTimePicker        
-> if byParticipants -> display: NumberInputBox        
***    








  
