## How to attach a new member to an existing kitchen?
This is the solution that I found, you've to Attach the 'new' kitchen to the old one with attach. This will add the member to the member table

```cs
var ctx = new MyEntities();
var existingPerson = new Person { Name = "Joe Bloggs" };
ctx.Persons.Attach(existingPerson);
ctx.SaveChanges();
```

Source: http://stackoverflow.com/questions/3920111/entity-framework-4-addobject-vs-attach <br />
More information about Attach https://msdn.microsoft.com/en-us/library/vstudio/bb896271(v=vs.100).aspx

My implementation in the API
This is added in the KitchenController:

```cs
// POST: service/Kitchen/Member/{id}
[ActionName("Member")]
[ResponseType(typeof(Kitchen))]
public async Task<IHttpActionResult> PostMember(int id, Members member)
{
      if (!ModelState.IsValid)
      {
          return BadRequest(ModelState);
      }
            
      IEnumerable<Members> memberSearchExist = from search in db.MembersSet
                                           where search.Email == member.Email
                                           select search;
      if (memberSearchExist.Any())
      {
          return Conflict();
      }

      Kitchen kitchen = await db.KitchenSet.FindAsync(id);
      if (kitchen == null)
      {
          return NotFound();
      }
      member.GamePoints = "100";
      kitchen.Members.Add(member);
      db.KitchenSet.Attach(kitchen);
      await db.SaveChangesAsync();

      return Ok(kitchen);
}
```