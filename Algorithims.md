The algorithms are used in data collection of the following areas:
* Service data - Collect data on the service for the current system run level.  Their status and security context.    
* Policy data - Details on policies (Booleans) for the service.
* Object data - Security context on objects related to the service.  


***

Hash values are computed by:  
1. Each configuration tuple for Service (S), Boolean/Policy (P), and File Context (C)  
2. A fingerprint hash is computed for each areas (S, B, C)  
3. A hash by domain is computed (chain hash of each # for S, B and C)  

 
## Algorithm 1. Build System Table
_System table hold summary data of test results and data._  
`Inputs:`  
`- System Name (N)`  
`- Date/Time (DT)`  
`- Test (T)`  
`- Service Fingerprint (SFP)`  
`- Policy Fingerprint (PFP)`  
`- Context Fingerprint (CFP)`  
`- Service Count (Sc)`  
`- Policy Count (Pc)`  
`- Context Count(Cc)`  
`Outputs:`  
`- Tuple of {N, DT, T, SFP, PFP, CFP, Sc, Pc, Cc}`    
	

## Algorithm 2. Build Service Tuple
_For each service build a tuple from raw data collected._  
`Inputs:`  
`- System Name (N)`  
`- Test Number (T)`  
`Outputs:`  
`1. For each system in system data:`  
`a. Get service name {S};`  
`b. Get service security context {C};`  
`c. Get service domain {D};`  
`d. Hash <— {S, D, C};`  
`2. Tuple of {N, T, S, C, D , Hash, Date/Time}`  

## Algorithm 3. Build File Context Tuple
_From the raw file context data build a file (object) context tuple extracting key items for hash_  
`Inputs:`  
`- System Name (N)`  
`- Test Number (T)`  
`Outputs:`  
`1. For each context in context data:`  
`a. Get Path {P};`  
`b. Get object type {Ot};`  
`c. Get object security context {C};`  
`d. Get object domain {D};`  
`e. Get object (O) name {On};`  
`f. Hash <— {P, Ot, C};`  
`2. Tuple of {N, T, P, Ot, C, D, Hash, Date/Time}`  


## Algorithm 4. Build System Policy Table
_From raw Boolean data build tuple, extracting domain and creating hash on key items._  
`Inputs:`  
`- System Name (N)`  
`- Test Number (T)`  
`Outputs:`  
`1. For each context in context data:`  
`a. Get Boolean name {p};`  
`b. Get Boolean Description {D};`  
`c. Get Boolean state {t};`  
`d. Get Boolean default state {Dt};`  
`e. Get Boolean domain {D};`  
`f. Hash <— {p, Dt, t, D};`  
`2. Tuple of {N, T, p, Dt, t, D, Hash, Date/Time}`  

## Algorithm 5. Build Fingerprint Hash
_For each area (Service, Policy and Context) generate a unique hash (fingerprint) based on a chain hash of each tuple value of that area._  
`Inputs:`  
`- System Name (N)`  
`- Test Number (T)`
`- Array of hashes for the area (S, P, C)`  
`Outputs:`  
`For each item in hash array:`  
`Set H1 = "";`  
`Set H2 = item from array;`  
`H1 || H2 <-- Hash as new H1;`  
`For item +1;`  
`H1 = item;`  
`H2 = Previous H1;`  
`H1 || H2 < -- Hash until end of array`  
`{Fp} <-- final hash`  


![FP Img](https://dl-web.dropbox.com/get/Research/SII-Fp.png?_subject_uid=5379007&w=AAD9_CasYm26pCWr9QbH9hogK-vwcu-KVL7sffrWp5qb-w)