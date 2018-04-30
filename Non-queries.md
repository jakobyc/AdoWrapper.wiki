```
public TestRepository : Repository
{
	public TestRepository() : base("ConnectionStringName") { }

	public int AddUser(string name, string email)
	{
		AdoParameters parameters = new AdoParameters();
		parameters.Add("@name", name);
		parameters.Add("email", email);

		return ExecuteNonQuery(@"
				INSERT INTO Users (DisplayName, Email)
				VALUES (@name, @email)", parameters);
	}
}
```