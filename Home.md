# Fuzzy Core

> Client Class
* SOCKET -> Current Client Socket
* LASTCONNECTIONTIME -> Client Connection Time
* CLOSEDSTATE -> Client Closing Status (Forcibly/Normal)
* PROCESS -> Is there process or no (1/0)

# Main Project;

```c#

using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using fuzzyControl.Server;
using System.Net;
using System.Net.Sockets;

namespace Server
{
    class Program
    {
        static void Main(string[] args)
        {
            Listener L = new Listener(new IPEndPoint(IPAddress.Any, 111));
            Console.WriteLine("Started");
            Console.ReadLine();
        }
    }
}

```
