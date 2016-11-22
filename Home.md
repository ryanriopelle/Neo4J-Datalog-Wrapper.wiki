Welcome to the Neoj4-Datalog-Wrapper wiki!

# Put Updates Here


### Connection Strings

+ Py2Neo 
+ Neo4J Python Driver - Successfully connected 
+ Bulbs Neo4J ORM 


## Neo4J Schema 

  ON :AgentType(Name)    ONLINE (for uniqueness constraint) 
  ON :Country(Name)      ONLINE (for uniqueness constraint) 
  ON :Organization(Name) ONLINE (for uniqueness constraint) 
  ON :Sector(Name)       ONLINE (for uniqueness constraint) 

Constraints
  ON (country:Country) ASSERT country.Name IS UNIQUE
  ON (organization:Organization) ASSERT organization.Name IS UNIQUE
  ON (sector:Sector) ASSERT sector.Name IS UNIQUE
  ON (agentname:AgentName) ASSERT agentname.Name IS UNIQUE
  ON (agenttype:AgentType) ASSERT agenttype.Name IS UNIQUE

