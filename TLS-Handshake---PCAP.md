# PCAP

The TLS conversation happens after establishing the TCP connection.

Note: The Message/Record can change based on the Key Exchange method that is used and Also the TLS version. But the basic are same.

## TLSv1.2

![image](https://user-images.githubusercontent.com/69865283/208285941-63845074-c5bc-42b1-97f6-6c0775c5ead8.png)

### Client Hello

![image](https://user-images.githubusercontent.com/69865283/208286146-7cc08da9-b373-499f-bf56-a910d7524230.png)

![image](https://user-images.githubusercontent.com/69865283/208286157-f41ff355-c0a4-4c13-80e1-9c3a728ad88e.png)

### Server Hello, Certificate, Server Hello Done

![image](https://user-images.githubusercontent.com/69865283/208286183-b02aa6fb-91ac-421c-a2fa-23dbac8d7d6d.png)

![image](https://user-images.githubusercontent.com/69865283/208286314-d6adc930-a821-4614-ba87-6088a8de702f.png)
 
![image](https://user-images.githubusercontent.com/69865283/208286331-6fdb0b7f-e88e-466d-89ba-533e15ef3159.png)

![image](https://user-images.githubusercontent.com/69865283/208286336-f3b0e29f-c0f9-4040-bf15-176748bc2e4b.png)

### Client Key Exchange, Change Cipher Spec, Finished

![image](https://user-images.githubusercontent.com/69865283/208286357-c8a4795d-84da-43cd-9463-fc8fa46ebe5c.png)

Note: The Finished Handshake is show as Encrypted Handshake message since once the Client generated the session key then it starts enrytping the message. So without that key wireshark is not able to tell whats in it.

In the Client Key Exchange the Pre Master Key is exchanged. But that key is encrypted with the Server's Public key. Only the Server can decrypt it using its Private Key. **Asymmetric key is used for the Key Exchange**

![image](https://user-images.githubusercontent.com/69865283/208286414-0629cc44-bdbd-4009-80c8-d2eb6aee8f01.png)

Then the client sends the Chnage cipher and Finished message to indicate that client successfully generated the session keys.

![image](https://user-images.githubusercontent.com/69865283/208286488-15ec0799-c6c9-41b1-8425-3a08dc8a969a.png)

**The **Finished handshake has the verification data** which is encrypted by the session keys by the client. We can see that by putting those keys in the wireshark**

![image](https://user-images.githubusercontent.com/69865283/208286873-7101e6f0-3d56-4193-9c6b-4194a80f8710.png)


### Change Cipher Spec, Finished

Once the server generates the session keys and verified that client also has successfully generated its session keys (by the Finished handshake from the Client). the Server proves the Client that it also generated the session keys (by server Finished handshake with the Encrypted verification data).

![image](https://user-images.githubusercontent.com/69865283/208286544-180c4286-e752-4a84-b58c-f29bd182575a.png)

### Application Data

![image](https://user-images.githubusercontent.com/69865283/208286666-ec82a3d3-206a-4ac5-9e95-712c3e74cc7a.png)


## TLSv1.3

![image](https://user-images.githubusercontent.com/69865283/208285994-a3703b64-f298-4309-883a-966fa9d04ce0.png)


