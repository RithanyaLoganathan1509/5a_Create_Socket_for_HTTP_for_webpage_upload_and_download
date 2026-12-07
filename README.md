# 5a_Create_Socket_for_HTTP_for_webpage_upload_and_download
## AIM :
To write a PYTHON program for socket for HTTP for web page upload and download
## Algorithm

1.Start the program.
<BR>
2.Get the frame size from the user
<BR>
3.To create the frame based on the user request.
<BR>
4.To send frames to server from the client side.
<BR>
5.If your frames reach the server it will send ACK signal to client otherwise it will send NACK signal to client.
<BR>
6.Stop the program
<BR>
## Program 
## Server:
```
import socket
s = socket.socket()
s.bind(("localhost",8081))
s.listen(1)
print("Server running...")
while True:
    c,addr = s.accept()
    request = c.recv(1024).decode()
    print("Request received")
    if "GET" in request:
        f = open("index.html","r")
        data = f.read()
        f.close()
        response = "HTTP/1.1 200 OK\n\n" + data
        c.send(response.encode())
    elif "POST" in request:
        data = request.split("\n\n")[1]
        
        f = open("upload.txt","w")
        f.write(data)
        f.close()
        c.send("HTTP/1.1 200 OK\n\nFile Uploaded".encode())
    c.close()
```
## Client:
```
import socket
s = socket.socket()
s.connect(("localhost",8081))
ch = input("1.Download 2.Upload : ")
if ch == "1":
    req = "GET / HTTP/1.1\nHost: localhost\n\n"
    s.send(req.encode())
    data = s.recv(4096)
    print(data.decode())
else:
    msg = input("Enter data to upload: ")
    req = "POST / HTTP/1.1\nHost: localhost\n\n" + msg
    s.send(req.encode())
    data = s.recv(1024)
    print(data.decode())
s.close()
```
## OUTPUT
## Upload: 
## Server:
<img width="296" height="68" alt="image" src="https://github.com/user-attachments/assets/090f4bac-ec1f-44ce-8a6f-2dd185f2e4c7" />

## Client:
<img width="405" height="147" alt="image" src="https://github.com/user-attachments/assets/9afc556e-ce1f-4095-bdaa-f3f6e802fcdb" />

## Download:
## Server:
<img width="165" height="72" alt="Screenshot 2026-12-07 190215" src="https://github.com/user-attachments/assets/e3e831f5-ac68-4204-8b5f-91b87cc5c7ce" />

## Client:
<img width="515" height="553" alt="image" src="https://github.com/user-attachments/assets/1b1f8708-e2d1-4e07-bb92-45912558a8c7" />

## Result
Thus the socket for HTTP for web page upload and download created and Executed
