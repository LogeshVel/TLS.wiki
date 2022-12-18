Welcome to the TLS wiki!

[TLS Handshake - Practical Networking utube](https://youtu.be/ZkL10eoG1PY)

[TLS Handshake Deep Dive](https://youtu.be/25_ftpJ-2ME)

Overview of TLSv1.2

![image](https://user-images.githubusercontent.com/69865283/208287181-3e9f8fb6-de25-4dda-99e6-e9c4d1961896.png)

**The TLSv1.3 reduced the round trip time and some enhancements**

# CIA

![image](https://user-images.githubusercontent.com/69865283/208284601-5d3ae2ba-3ae7-49b9-9ae5-1385aed828b8.png)


![image](https://user-images.githubusercontent.com/69865283/208284646-400bad18-db74-4d81-ab6d-c40a344e1db2.png)

## Encryption

![image](https://user-images.githubusercontent.com/69865283/208285273-3c974c20-e8f8-44ff-b073-4edc5e2de795.png)

![image](https://user-images.githubusercontent.com/69865283/208285329-296882ae-766e-488d-8391-811b53955387.png)

### Public and Private keys

![image](https://user-images.githubusercontent.com/69865283/208285373-f66ba8f3-49e3-4ebf-b7b9-d68c1f9638be.png)



## Data Integrity

![image](https://user-images.githubusercontent.com/69865283/208284780-658039e6-1a7f-4bfc-85b1-b7d46f69601e.png)

![image](https://user-images.githubusercontent.com/69865283/208284876-eb892367-4b61-4414-bdfe-8a102d5277ca.png)

The Key is not sent in the wire.. but the hash is calculate by Message + key. And the Message and the hash is sent over the wire. If the attacker modifies the message and recalculates the hash for the message (normal hashing) and sends, the reciver can identify that tamper on the message. since the hash needs to be calculated with the Key.

![image](https://user-images.githubusercontent.com/69865283/208284960-3adc5459-7e62-4bc0-bd50-438d2472505c.png)

This Concept of combining the message and key to produce the Hash is called **MAC**

### MAC

![image](https://user-images.githubusercontent.com/69865283/208285159-def850cb-9c4e-4be2-8d08-a1a24356a291.png)

# Key Exchange

C is provided by encryption

IA is provided by MAC

for this we need secret keys that too symmetric keys. 

![image](https://user-images.githubusercontent.com/69865283/208285091-556a7d1d-c5b8-4f94-ba0e-e31162a7ceab.png)


# Cipher Suite

![image](https://user-images.githubusercontent.com/69865283/208285756-b9bf80d5-614c-4b9a-9b3f-5a822a473b40.png)







