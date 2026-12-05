Page 1 of 3A basic server using sockets isn't difficult and it might be all you need. Find out how to wait for the first to finish and more. This is an extract from our advanced book on the ESP32 in C.

## **Master****T****he ESP32****I** n C:  
WiFi with the ESP-IDF, FreeRTOS, LwIP & MbedTLS

#### By Harry Fairhead & Mike James

[](<https://www.amazon.com/dp/1871962684?_encoding=UTF8&qid=&sr=&linkCode=ll1&tag=iprog-20&linkId=13e3793e24ef8654297f065cab51686a&language=en_US&ref_=as_li_ss_tl>) Buy from [Amazon](<https://amzn.to/48L2fzK>).

#### Contents

  * **Chapter 1 FreeRTOS Basics**
  * **Chapter 2 Locks and Synchronization**
  * **Chapter 3 Practical Tasks  
Extract:**[ Practical Tasks](<https://www.i-programmer.info/programming/148-hardware/18572-master-the-esp32-wifi-practical-tasks.html>)
  * **Chapter 4 Data Structures**
  * **Chapter 5 Basic WiFi**
  * **Chapter 6 Using LwIP**
  * **Chapter 7 Sockets and HTTP Clients  
** **Extract** : [Sockets](<https://www.i-programmer.info/programming/148-hardware/19052-master-the-esp32-wifi-sockets.html>)
  * **Chapter 8 Socket Server  
Extract:**[ A Server Using Sockets](<https://www.i-programmer.info/programming/148-hardware/19323-master-the-esp32-wifi-a-server-using-sockets.html>)**** NEW!!!****
  * **Chapter 9 Details of Cryptography  
Extract: **[AES](<https://www.i-programmer.info/programming/148-hardware/18701-master-the-esp32-wifi-aes.html>)
  * **Chapter 10 SSL/TLS and HTTPS**
  * **Chapter 11 SSL Server**
  * **Chapter 12 UDP For Speed**
  * **Chapter 13 SNTP For Timekeeping**
  * **Chapter 14 SMTP For Email**
  * **Chapter 15 MQTT For The IoT**
  * **Chapter 16 Advanced WiFi and AP Mode  
Extract: **[ ESPNow](<https://www.i-programmer.info/programming/148-hardware/18511-master-the-esp32-wifi-espnow.html>)
  * **Appendix I Advanced WiFi Configuration**

<ASIN:B0G5M76KLB>

## Socket Server

Servers are always slightly more difficult than clients because of the need to service requests from clients that arrive at a time determined by the client not the server. There is also the problem of having to handle more than one client at a time. However, FreeRTOS makes this much easier.

## Bind a Socket to an Address

Servers follow the same initial setup as a client. However ,when it comes to activating the socket they use bind rather than connect. To assign a server socket to the address it will respond to, use bind: 

    int bind(int sockfd, const struct sockaddr *addr, 
                                     socklen_t addrlen);

Beginners often ask what the difference is between connect and bind. The answer is that connect makes a connection to the socket with the specified address whereas bind makes the socket respond to that address. Put another way, use connect with a client socket and bind with a server socket. 

## Listen and Accept

If you have opened a socket and bound it to an IP address then it is acting as a server socket and is waiting for a connection. How do you know when there is a connection, and how do you know when to read or write data? Notice this problem doesn't arise with a client socket because it initiates the complete connection and sends and receives data when it is ready.  The function:

    int listen(int sockfd, int backlog);

sets the socket as an active server. From this point on it listens for the IP address it is bound to and accepts incoming connections. The backlog parameter sets how many pending connections will be queued for processing. The actual processing of a connection is specified by:

    int accept(int sockfd, struct sockaddr *addr,  
        socklen_t *addrlen);

The accept command provides the address of the client trying to make the connection in the sockaddr structure. It also returns a new socket file descriptor to use to talk to the client. The original socket carries on operating as before. Notice that this is slightly more complicated than you might expect in that it is not the socket that you created that is used to communicate with the client. The socket you created just listens out for clients and creates a queue of pending requests. The accept function processes these requests and creates new sockets used to communicate with the client. This still doesn't solve the problem of how the server detects that there are clients pending. This is a complicated question with many different solutions. You can set up the listening socket to be either blocking or non-blocking. If it is blocking then a call to accept will not return until there is a client ready to be processed. If it is non-blocking then a call to accept returns at once with an error code equal to EAGAIN or EWOULDBLOCK. So you can either use a blocking call or you can poll for clients to be ready. A more complex approach would be to use another thread to call the select() function which performs a wait with no CPU overhead while the file descriptor isn't ready.

## A Simple Server

A server is more or less the same as a client from an implementation point of view. The only real difference is that it has to wait until a client connects before dealing with a transaction.  This first server example, in folder Server1 , is intended to be as simple as it can be so as to make clear how it works. The first step is to create the socket and this follows the same pattern as for the client. First we create a suitable socket for TCP/IP:

        int sockfd = socket(AF_INET, SOCK_STREAM,  
                                            IPPROTO_IP);    

For a server, the address associated with the socket is the range of local IP addresses that the server will respond to. In many cases INADDR_ANY is appropriate as this simply means that the server will respond to any IP address that the machine supports:

        struct sockaddr_in addr;
        addr.sin_family = AF_INET;
        addr.sin_port = htons(80);
        addr.sin_addr.s_addr = INADDR_ANY;

Instead of connecting the socket to an endpoint we now bind the socket to the address and start listening for incoming connections:

        bind(sockfd, (struct sockaddr *)&addr,   
                          sizeof(addr));
        listen(sockfd, 3);

We can now use accept to wait for a client to connect:

    struct sockaddr_storage client_addr;
    socklen_t addr_size = sizeof client_addr;
    int client_fd = accept(sockfd,  
            (struct sockaddr *)&client_addr, 
                                              &addr_size);

At this point our program is blocked waiting for a client to connect to the socket. If you want to keep processing things in this task then you need to use a socket in a way that doesn’t block.  For the moment we can assume that when accept returns there is a new socket descriptor in client_fd and details of the client in client_addr. Again for simplicity, we are not going to check to see who the client is, just serve them a web page. The client will first send the server an HTTP GET packet, assuming they do want to GET a web page. We can read this in using: