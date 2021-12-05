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
  > QueryName- this param is text string which typing of user (required).\\
  > Year- this param is time period of creation film (optional).\\
  > Rating- this param is time period of creation film (optional)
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
Return: the UI and downloaded files.

5. AddCategorie (POST)
6. Download (POST)
7. TrackingDownload (GET)
8. StopDownload (GET)