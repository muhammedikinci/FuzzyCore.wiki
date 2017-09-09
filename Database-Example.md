### Database Example

```c#
using FuzzyCore.Database;
namespace DatabaseExample
{
    class Example
    {
        dataBase db = new dataBase(dataBase.databases.MONGODB, "NetworkApp");
        db.init();
        if (db.Mongodb.MongoInıt)
        {
            var collection = db.Mongodb.monData.GetCollection<User>("Users");
        }
    }
}


```