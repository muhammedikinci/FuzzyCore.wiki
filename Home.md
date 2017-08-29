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
using FuzzyCore.Server;
using FuzzyCore.Database;
using FuzzyCore.Database.Models;
using System.Net;
using System.Net.Sockets;

namespace Test
{
    class Program
    {
        static void Main(string[] args)
        {
            ConsoleMessage message = new ConsoleMessage();
            FuzzyServer Server = new FuzzyServer(new IPEndPoint(IPAddress.Any, 111));
            Server.startListen();
            if (Server.socketState)
            {
                Console.WriteLine("Started");
            }
            dataBase db = new dataBase(dataBase.databases.MONGODB, "NetworkApp");
            UserOperations op = new UserOperations(db);
            User CurrentUser = op.Get("muhammed", "1357911");
            if (CurrentUser.permission != "FAIL")
            {
                message.Write(CurrentUser.name, ConsoleMessage.MessageType.SUCCESS);
            }
            else
            {
                message.Write(CurrentUser.permission, ConsoleMessage.MessageType.ERROR);
            }
            Console.ReadLine();
        }
    }
}

```
