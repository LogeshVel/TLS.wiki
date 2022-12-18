![image](https://user-images.githubusercontent.com/69865283/208280862-3b35c946-415e-4d18-9aa9-7a4383f363d1.png)

**CIA**

- Confidentiality

- Integrity

- Authentication

Before even starting the TLS handshake (i.e connecting to the server), the server has its Certificate, Public key and Private Key

![image](https://user-images.githubusercontent.com/69865283/208280955-176a6b61-7bbf-49bf-b35d-73c645c94f36.png)

# Client Hello

![image](https://user-images.githubusercontent.com/69865283/208281056-6d8fd42f-8573-4524-b8c4-b84210b177b3.png)

**Cipher Suites** are nothing but the collection/set of protocols to achieve **CIA**.

# Server Hello

![image](https://user-images.githubusercontent.com/69865283/208281427-dd9a5825-e738-427b-bf14-ae7b501d3cf2.png)

Server will select the cipher suite from the list of suites provided by the Client.

At this point, the informations that the client and server knows are

![image](https://user-images.githubusercontent.com/69865283/208281509-e85b781d-48a0-4de8-b89a-f6b7140b8109.png)

# Certificate record

![image](https://user-images.githubusercontent.com/69865283/208281634-813f43fa-9e84-4912-a047-0e0204372df9.png)

After the Certificate record the Client gots 2 new informations

- Server Certificate

- Server Public key (which is present in the certificate)

# Server Hello Done

![image](https://user-images.githubusercontent.com/69865283/208281724-c1f6c425-73ad-4ce8-8e73-969a52b73ed3.png)

Dummy message to indicate that **Server Hello is done**. The Different varients of the TLS handshake may send some more info in the Server Hello so at the end there is Server Hello done message to indicate the Server Hello is done.























