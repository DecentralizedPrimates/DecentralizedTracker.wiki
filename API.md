![Back-End](https://docs.google.com/presentation/d/1reEwWSOtkZ1mi3biYRhmi-oBwie2hFwO_PCLZX7AE1Y/edit#slide=id.g105653d957a_3_49)
For interacting with the network local client API should contain the following endpoints: 
* MainDefaultFilms  
Use: Gives the UI with the most popular files to display by default.  
Type: GET.  
No parameters.  
Return: UI and torrent list of most popular torrent.  

* SearchQuery    
Use: used to searching torrents by name, studio, years, etc.  
Type: GET  
Parameters:  
  > QueryName- this param is text string which typing of user (required).  
  > Year- this param is time period of creation film (optional).  
  > Rating- this param is the rating of film (optional)  
  > Country  
  > Studio  
  > Quality  
  > Recent  
Return: torrent list of id and preview which fits the params  

* GetTorrentById  
Use: used to get the files info and actors by id torrents and to get UI FilmScreenInfo.  
Type: GET  
Parameters:  
  > Id- this param is Id of torrent which selected of user (required).  
Return: torrent list of info, files, actors and UI.  

* GetSettingsUI  
Use: used to get UI settings  
Type: GET   
No Parameters.  
Return: UI.   

* PostSettings  
Use: used to get the files info and actors by id torrents and to get UI FilmScreenInfo.  
Type: POST  
Parameters:  
  > Params - the list of settings parameters such as directory, limit of speed downloading, etc.  

* GetUploadUI  
Use: used to get UI to uploading the files.  
Type: GET  
No parameters.  
Return: the UI for uploading files.  

* GetDownloads  
Type: GET  
Use: used to get all previously downloaded files.  
No parameters.  
Return: the UI and the list of previously downloaded files.  

* GetUploadeds  
Type: GET  
Use: used to get all previously uploaded files.  
No parameters.  
Return: the UI and the list of previously uploaded files.  

* PostUpload  
Type: POST  
Use: used to upload file and its properties such as name, description, images, etc.  
Parameters:  
  > File - uploaded file  
  > Params - the list of all properties name, description, etc.  

* AddCategorie  
Type: POST  
Use: used to add a category to an already uploaded file.  
Parameters:  
  > Categories - the list of strings which are the categories  

* Download  
Type: POST  
Use: used to downloading files.  
Parameters:  
  > Id - the Id of downloaded file.   
 
* StopDownloading  
Type: GET  
Use: used to stop downloading or uploading some file.  
Parameters:  
  > Id - the Id of file which downloads or uploads must be stopped.  