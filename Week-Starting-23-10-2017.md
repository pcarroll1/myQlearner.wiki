### Week 3 - Don't Knock It till you Websocket

With my project in my mind I began to ask myself the inaugural question, How? I had never attempted this before therefor I wasn't even sure if this was possible. Therefor the first task that I set myself was to create an interface between an active q environment and a web browser. I reasoned that if this was possible then there was no reason that I would be able to progress. For those who are unaware, a free 32-bit version of q can be downloaded from the [KX Systems Website](https://kx.com/download/).
The first thing I did was open a q process and have it listen on a port. This can be done in one of two ways, i.e. from the command line `$ q -p 5000` or within the q process `q)\p 5000`.
Following this I went to my browser and typed in localhost:5000 and voila! a white screen appeared. I returned to my q process and typed in the following line of code:

                    `q)trade:([]time:12:00,13:00,14:00;price:13. 12.5 14.;volume: 20 10 30)`

The above line of q code is standard code to create a table, with three columns time, price & volume with three records. When I reloaded the browser page I viewed that same table

>                                            time  price volume
>                                            ------------------
>                                            12:00 13    20    
>                                            13:00 12.5  10    
>                                            14:00 14    30   

Whilst this was still some distance away from where I wanted to be in my project, it signified an important boundary that I had to cross, I would be able to interact with a q session via a web browser. But how would I interact with the q session in such a way that a user could input some q code and have that code interpreted and given the output? Enter Websockets.
The latter portion of the week was spent creating a basic html script which would provide an interface to a connection function which would check if the q session was active and if so connect to it, whilst displaying an output to the user to show both outcomes.

    function connect()
    {if ("WebSocket" in window)
     {var l = window.location;ws = new WebSocket("ws://" + (l.hostname ? l.hostname : "localhost") + ":" + (l.port         ? l.port : "5000") + "/");
      out.value="connecting..." ;
      ws.onopen=function(e){out.value="connected";}         
      ws.onclose=function(e){out.value="disconnected";}
      ws.onmessage=function(e){out.value=e.data;}
      ws.onerror=function(e){out.value=e.data;}
     }else alert("WebSockets not supported on your browser.");
    }

The above function is called when the user clicks the connect button, checks if the port is active and if so displays a connected/disconnected message to the user.

Once the connection is made values in an input field can be sent to the q session. However there must be q logic put in place to return meaningful values to the user in the output field. Therefor a function [.z.ws](http://code.kx.com/wiki/Reference/dotzdotws) must be defined; the function that is called when a websocket arrives i.e. if a user wanted to simply echo back a sent input to a q session .z.ws could be defined as follows `.z.ws:{neg[.z.w]x}`. However for the purpose of this application it may be more useful to out put the value of an input i.e. `.z.ws:{neg[.z.w]value x}`. This function now allows users to type q code into an input field and run a line of code and get the output of this code in an output field. I would call this progress.