### Database Example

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

namespace Example
{
    class Program
    {
        static void Main(string[] args)
        {
            ConsoleMessage message = new ConsoleMessage();
            Listener L = new Listener(new IPEndPoint(IPAddress.Any, 111));
            Console.WriteLine("Started");
            UserOperations op = new UserOperations();
            User CurrentUser = op.Get("muhammed", "1357911");

            message.Write(CurrentUser.premission, ConsoleMessage.MessageType.ERROR);

            Console.ReadLine();
        }
    }
}

```