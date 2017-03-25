![strat2json](https://gratipay.com/strat2json/image?size=large)
# What is strat2json?
This module converts Strat-O-Matic print file (PRT) data into JSON objects.
# What is strat2json for?
A module that can be included in applications where a conversion of PRT data to JSON is needed.
# What problem does strat2json solve?
Removes the tedious file-parsing process, and returns the data as JSON.
# Data Models
## League Standings
    {                                          
        year: String,                          
        conferences: [                         
            conference: String,                
            divisions: [                       
                division: String,              
                teams: [                       
                    teamCity: String,          
                    teamAbbreviation: String,  
                    W: String,                 
                    L: String,                 
                    PCT: String,               
                    GB: String                 
                ]                              
            ]                                  
        ]                                      
        errors: [                              
            message: String                    
        ]                                      
    }                                          
