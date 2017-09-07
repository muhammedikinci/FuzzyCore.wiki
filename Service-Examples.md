```c#
Fuzzy.FuzzyServiceClient cl = new Fuzzy.FuzzyServiceClient("BasicHttpBinding_IFuzzyService");
label1.Text = "Server Status : " + cl.GetServerStatus().ToString();
label2.Text = "Client Count : " + cl.GetClientCount().ToString();
label3.Text = "Listenin IP And Port : " + cl.GetListeningIPAndPort().ToString();
label4.Text = "Selected Database : " + cl.GetSelectedDatabase().ToString();
label5.Text = "Last Command : " + cl.GetLastCommand();
label6.Text = "Accept Status : " + cl.WorkingAcceptTask().ToString();
label7.Text = "Receive Status : " + cl.WorkingReceiveTask().ToString();
```