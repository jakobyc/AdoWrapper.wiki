
```
public TestRepository : Repository
{
	public TestRepository() : base("ConnectionStringName") { }

	// Without parameters:
	public DataTable GetUsers()
	{
		return GetDataTable("SELECT * FROM Users");
	}

	// With parameters:
	public DataTable GetUser(string id, string name, string email)
	{
		AdoParameters parameters = new AdoParameters();
		parameters.add("@id", id);
		parameters.add("@name", name);
		parameters.add("@email", email);

		return GetDataTable(@"
				SELECT *
				FROM Users
				WHERE Id = @id
				AND Name = @name
				AND Email = @email", parameters);
	}
}
```