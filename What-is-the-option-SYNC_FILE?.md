#### When you run command `butgg.bash --setup` or `butgg.bash --setup config`, you will be see a question like that:
```
Read more https://github.com/mbrother2/backuptogoogle/wiki/What-is-the-option-SYNC_FILE%3F"
 Do you want only sync file(default no)(y/n): 
```
- If you choose `y`, it means you only want to SYNC from your backup directory on your server to Google Drive. It is fast but only 1 backup exists on Google Drive. REMEMBER it will be delete extraneous remote files( on Google Drive) which do not exist on your server to be sure your backup directory and your Google Drive are same.
- If you choose `n`, it means you want to UPLOAD backup directory on your server to Google Drive. It is slower but can keep many backups exist on Google Drive.
