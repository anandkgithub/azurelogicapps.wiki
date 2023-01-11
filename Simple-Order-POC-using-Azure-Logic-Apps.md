Welcome to the Order POC using azure logic app 

1. Created workflows for Order Initiated, Notification and Audit storage
2. Order exceptions and audit messages will be stored in service bus using queues
3. Audit messges store into DB and blob storage 
4. Order Notification workflow uses webhook url 
5. Back-end services uses Node.js with ngnrok for publicly accessible web URL (there two node services running 1) Order Created 2) Order completed)




![azurelogicapp_poc](https://user-images.githubusercontent.com/13168047/211823322-f886a065-c400-4244-90ce-9ffcb2d68c02.jpg)


Order Initiated workflow execution flow 
1. run node js for order created service
2. ngrok command and register
![image](https://user-images.githubusercontent.com/13168047/211832790-de65f7e0-2bbb-4c1d-b9e2-22bc6f8bdb34.png)

3. Execute the workflow in azure portal 

![image](https://user-images.githubusercontent.com/13168047/211833226-e4d008cc-f554-4c94-9d6e-6ecb6549d8f4.png)
![image](https://user-images.githubusercontent.com/13168047/211833320-4e38b8cf-7659-40e7-9dd5-6e955a38ce07.png)
![image](https://user-images.githubusercontent.com/13168047/211833413-7cbb17e6-6a43-4405-a72d-5a987a51d5f8.png)




