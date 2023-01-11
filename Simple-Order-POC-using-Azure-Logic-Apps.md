Welcome to the Order POC using azure logic app 

1. Created workflows for Order Initiated, Notification and Audit storage
2. Order exceptions and audit messages will be stored in service bus using queues
3. Audit messges store into DB and blob storage 
4. Order Notification workflow uses webhook url 
5. Back-end services uses Node.js with ngnrok for publicly accessible web URL (there two node services running 1) Order Accepted 2) Order completed)




![azurelogicapp_poc](https://user-images.githubusercontent.com/13168047/211823322-f886a065-c400-4244-90ce-9ffcb2d68c02.jpg)
