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


- **The Client verifies that the server provided Certificate is legitimate by validating the signature in the Certificate using the CA's public key**

- **Is the Server is the true owner of the Certificate. that is validated by verifying the Server has the matching Private key. This is verified by the next record in the Handshake**

# Client Key Exchange

![image](https://user-images.githubusercontent.com/69865283/208282079-f24d8ed9-b3f5-490a-915f-355ef1f6a584.png)

The both of the goals of the **Client Key Exchange** is done by the **_Pre Master Secret_**

![image](https://user-images.githubusercontent.com/69865283/208282092-6005a113-d8de-48be-843f-bfee21e3594e.png)

The **_Pre Master Secret_** is sent as encrypted by the Servers Public key.

![image](https://user-images.githubusercontent.com/69865283/208282128-53c85e72-25aa-4416-9d09-86d05f1775fe.png)

Now, if the Server has the matching Private key then it can able to decrypt that message and find the Pre Master Key which is the Seed value for the Session keys.

![image](https://user-images.githubusercontent.com/69865283/208282162-4881443d-8def-4a85-b0a7-71ad29c44f69.png)

## Generating Master Secret from Pre Master Secret

![image](https://user-images.githubusercontent.com/69865283/208282213-fd663cc6-02a2-417d-a3a1-4ca3c943e10c.png)

## Generating Session keys from Master Secret

TLS uses Asymmetric keys for key exchange and Symmetric keys for the Bulk data transfer. Since the computation of Asymmetric keys are expensive.

![image](https://user-images.githubusercontent.com/69865283/208282257-ba1dd611-34c8-4717-8881-2f2cdb927e46.png)

We have 4 session keys at the both sides. 

- Client session keys (Encryption key is for Confidentiality, another key is for Integrity and Authentication)

- Server session keys (same as client)

**TLS is creating 2 separate tunnels**

- One is used to protect the data from the Client to the Server

- Another is used to protect the data from the Server to the Client


The Data sent from the Client is encrypted by the Client session keys and the server which receives the data also decrypts using the same Client session keys that it has.

Vice versa for the Server data.

When the Server sends the data is encrypted by the Server using the Server session keys and the client that recieves the server data decrypts using the Server session keys that it has.

The Benefit of this

1. Even if the Client and the Server send the exact identical duplicate data sets to eachother since they are going to be encrypted using the different keys they look different on the wire.

2. If someone who tries to bruteforce the key at best they can only capture and decrypt half of the coversation (conversation in only one direction).


![image](https://user-images.githubusercontent.com/69865283/208282537-45641688-e403-4c71-b078-0bbea9716c14.png)

![image](https://user-images.githubusercontent.com/69865283/208282579-55c52500-4c4f-498c-9496-705001419073.png)

# Change Cipher Spec - record

Just the indication to the server from the client that i have derived the session keys and can able to speak securely

![image](https://user-images.githubusercontent.com/69865283/208282610-d0ef2133-cddd-413f-bbf0-1f041f0b3d99.png)

# Finished

This Handshake is actually encrypted. In the wireshark you cannot see this record as the Finished but it shows as Encrypted Handshaked message.

![image](https://user-images.githubusercontent.com/69865283/208282666-e681c98c-eaf4-4a58-ac41-ff620da6ef0b.png)

With the Enrypted Verification.

## Handshake Hash

![image](https://user-images.githubusercontent.com/69865283/208282709-a03149bf-bbb4-4f4f-9c3e-ac72208bcf69.png)

## Verification Data

![image](https://user-images.githubusercontent.com/69865283/208282724-1754470a-06f6-4a38-b8f4-1f28eb4b4ab2.png)

## Encrypted Data

![image](https://user-images.githubusercontent.com/69865283/208282781-10c97390-20eb-4747-9220-8707343afc50.png)


On the Other end, the Server also derive the Verification data from the handshake and the master key. 

When the server recieves the Encrypted verficiation data from the client it decrypts the verification data using the Client session keys that Server has and validated the verification data against the Verification data that it derives.

if matched then the Server cames to know that the Client has the exact session keys.

![image](https://user-images.githubusercontent.com/69865283/208282896-b23ed534-d2fc-482d-8ec9-52a66884c650.png)

If someone tampered any of the handshake in the middle then the Verification data will be different for the client and Server.

**At this point, Server knows that the Client has the correct session keys**

To Prove the Client that Server has the correct session keys the same preocess is reversed.

# Change Cipher Spec, Finished - Server side

![image](https://user-images.githubusercontent.com/69865283/208283009-688bc822-fe54-4507-8535-5df67a1588d2.png)

![image](https://user-images.githubusercontent.com/69865283/208283404-2b80d62c-afef-4093-ae07-80396702213f.png)

The Client will receive that encrypted verification data and decrypt it with the Server session keys. And validates with the Verification data that it derives as the same way like Server derived.

![image](https://user-images.githubusercontent.com/69865283/208283444-ab144101-a522-490b-bb8a-6fe0e23885e1.png)

![image](https://user-images.githubusercontent.com/69865283/208283460-59b649c0-279d-49cb-b648-63188d13d94a.png)




















































