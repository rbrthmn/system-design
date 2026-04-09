# Ticketmaster

## FUNCTIONAL REQUIREMENTS

1. **Event visualization:** Users must be able to view the events available on the platform  
2. **Event search:** Users must be able to search for specific events on the platform  
3. **Ticket purchase:** Users must be able to purchase tickets to participate in these events  

---

## NON-FUNCTIONAL REQUIREMENTS

1. The system must support **10 million concurrent active users** on major event days  

2. The system must prevent **ticket-buying bots** on major event days and **MUST NOT favor users in privileged geolocations**  

3. Event search must be **intelligent**, tolerate typos, and find words by proximity (**stemming**)  
   - Example: Search = house | Result = houses, mansion, small house, etc.  

4. The system must prevent two users from purchasing the same **ticket / seat** (**CONSISTENCY - CONCURRENCY**)  

5. The system must have **low latency** for event search (**< 500ms**)  

6. The system must be able to support a **high read throughput ratio (100:1)**  

7. The system must operate in **high availability mode**