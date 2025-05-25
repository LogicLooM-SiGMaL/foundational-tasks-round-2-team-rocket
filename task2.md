
Activity 1 :

  SELECT name,rank FROM crew



Activity 2:

  SELECT ship_name,ship_type FROM ships
  
  
Activity 3:
	
  SELECT map_name,treasure_location FROM maps



Activity 4:

  SELECT 
      crew.name AS crew_member, 
      crew.rank, 
      ships.ship_name 
  FROM 
      crew
  JOIN 
      ships ON crew.ship_id = ships.ship_id



Activity 5:

-- List all routes:   
  SELECT 
      ships.ship_name, 
      routes.start_location, 
      routes.end_location, 
      routes.distance_km 
  FROM 
      routes
  JOIN 
      ships ON routes.ship_id = ships.ship_id;

-- Find the longest journey:   
  SELECT 
      ships.ship_name, 
      routes.start_location, 
      routes.end_location, 
      routes.distance_km 
  FROM 
      routes
  JOIN 
      ships ON routes.ship_id = ships.ship_id
  ORDER BY 
      routes.distance_km DESC
  LIMIT 1



Activity 6:

  SELECT 
      rank, 
      COUNT(*) AS num_pirates 
  FROM 
      crew 
  GROUP BY 
      rank	



Activity 7:

  SELECT 
      maps.map_name, 
      maps.treasure_location 
  FROM 
      ships
  JOIN 
      routes ON ships.ship_id = routes.ship_id
  JOIN 
      maps ON routes.end_location = maps.treasure_location
  WHERE 
      ships.ship_name = 'The Black Pearl'


Activity 8:

  SELECT 
      ships.ship_name, 
      COUNT(crew.crew_id) AS crew_count 
  FROM 
      ships
  JOIN 
      crew ON ships.ship_id = crew.ship_id
  GROUP BY 
      ships.ship_id, ships.ship_name
  ORDER BY 
      crew_count DESC
  LIMIT 1

