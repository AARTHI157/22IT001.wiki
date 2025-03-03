step 1:personal-api.py code
![image](https://github.com/user-attachments/assets/f638b60f-d797-4d07-adc7-70deb6eab740)
step 2 :python personal-api.py
![image](https://github.com/user-attachments/assets/c2f10571-7668-446b-abf0-2d311777ecb2)
step 3:docker build -t 22it050-personal-api .
![image](https://github.com/user-attachments/assets/394f00e6-a942-445b-8dae-b24f0aacb560)
step 4:docker login
![image](https://github.com/user-attachments/assets/24952958-7a29-479a-a9ed-1cb6f9ac9b51)
step 5:docker images
![image](https://github.com/user-attachments/assets/f8f50852-8ea5-45d0-9fcd-58b47168672f)
step 6:docker tag 22it001-personal-api aarthi1015/22it001-personal-api:latest
       docker tag  e8a9a26bc730   aarthi1015/22it001-personal-api:latest  
![image](https://github.com/user-attachments/assets/5ace26e8-6055-4df1-8d30-37fc6b4716db)
step 7:docker push aarthi1015/22it001-personal-api
![image](https://github.com/user-attachments/assets/95043f80-4ecf-4b3c-a4f2-982edde20876)
step 7:docker build -t 22it001-ml-model . 
step 8:docker images
![image](https://github.com/user-attachments/assets/db90ef96-9e6e-4b4f-9a7a-391c139a51bf)
step 9:docker push aarthi1015/22it001-ml-model:latest
![image](https://github.com/user-attachments/assets/74f144a6-8852-4791-a636-25c78b3b51df)



