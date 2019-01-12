## With mapping:
### Data Transfer Object (DTO):
```
public class User
{
	[Column("Id")]
	public string Id { get; set; }
	[Column("Name")]
	public string DisplayName { get; set; }
	[Column("Email")]
	public string Email { get; set; }

	[Column("Confirmed")]
	public bool EmailConfirmed { get; set; }

	[Column("JoinedOn")]
	public DateTime JoinedDate { get; set; }
}
```

### Repository:
```
public TestRepository : Repository
{
	public TestRepository(RepositoryConfig config) : base(config) { }

	public ICollection<User> GetUsers()
	{
		return Execute<User>("SELECT * FROM Users");
	}
}
```

## Without mapping:
```
public TestRepository : Repository
{
    public TestRepository(RepositoryConfig config) : base(config) { }

    public ICollection<User> GetUsers()
    {
        ICollection<User> users = new List<User>();

	using (IDbConnection connection = CreateConnection())
	{
	    using (IDbCommand command = CreateCommand(connection, "SELECT * FROM Users"))
	    {
	        using (IDataReader reader = command.ExecuteReader())
		{
		    while (reader.Read())
		    {
		        // Mapping logic:
		        User user = new User();
		        user.Id = reader["Id"].ToString();
		        user.DisplayName = reader["Name"].ToString();
			user.Email = reader["Email"].ToString();
			user.EmailConfirmed = Convert.ToBoolean(reader["Confirmed"]);
			user.JoinedDate = Convert.ToDateTime(reader["JoinedOn"]);

			users.Add(user);
		    }
		}
	    }
	}
	return users;
    }
}
```