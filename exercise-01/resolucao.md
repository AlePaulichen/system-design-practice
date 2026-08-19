# Step 1 - Requirements

## Functional requirements
- The main functionality short the URL, in this case the user should be able to input a URL which will be shortened and a shortcode will be generated.
- When a user visits a short URL, the system resolves it and redirects to the original URL.
- It's out of the scope to have custom aliases in the shortened URL (e.g. short.ly/my-brand)
- The expiration time is not defined, let's assume it is 1 year, but it can be customized by the user.
- Every URL even if already been used will generate a new shortcode
- The system will use HTTP 302 redirects to preserve the ability to track analytics and support link expiration

## Non-functional requirements
- High read troughput - The read requests are more common, redirect
- Latency - The redirects must be near-instantaneous - (< 100ms p99)
- Availability - The system should be highly available - uptime (99.99% SLA)
- Scalability - The system should scale according to the traffic
- The shortcodes must be unique and collision-free


# Step 2 - Capacity Estimation

## Daily active users (DAU) and Monthly active users (MAU)
Since this is a large-scale service, similar to bit.ly, let's assume we have 100 million daily active users (DAU).

**DAU** 100.000.000 = 1*10^8 = **100 Mi**
**MAU** 1*10^8 * 7 * 4 = 2.8*10^9 = **2.8 Bi**

## Throughput
- Read:Write ratio - 100:1 which means for every URL created it gets clicked ~ 100 times

**Write throughput**
- The only write request is to create the short URL. 
- Since the exercise explicit says that is a high read system, I'll assume that the only 10% of the DAU creates a new short URL

Writes/day => 10% of DAU = 1*10^8 * 10^-1 = 1*10^7 = **10M req per day**

86400,00 = **8,64*10^4 = seconds in a day**

WPS => 10.10^6 / 8,64*10^4 = ~ 1,16.10^2 = **aprox 116 writes per seconds**

**Read throughput**
- Everytime the user navigates to a shortened URL it counts as a read request

Reades/day = 1 URL * 100 = 100 times accessed = 10M URL creates in a day = 1*10^2 * 1*10^7 = 1*10^9 = 1.000.000.000 = **1 Bi reads per day**

RPS => 10*10^8 / 8,64*10^4 = ~ 1,16.10^4 = **aprox 11.600 reads per second**

## Storage

10 M records per day 

**Data** 
shortcode - 7-char string = ~7 bytes
long_url - string (avg URL) = ~500 bytes
timestamp - int64 (Unix timestamp) = 8 bytes 
expiration - int64 = 8 bytes
user_id - UUID = 16 bytes

According to this data, it's about 540 bytes = 0,54 KB = **Safety 1KB per record**

Total (day) => 1*10^7 * 1 = 1*10^7 kb per day / 1*10^6 GB = **10 GB per day**
Total (year) => 10 GB * 365 days = 3.650 GB = **3,65 TB per year**
Total (5 years) => 3,65 TB * 5 years = 18 + 2,5 = **18,25 TB in 5 years**

**Availability**
99.99% SLA = 3 replicas nodes/regions

Total (day) => 10GB * 3 = **30 GB per day**
Total (year) => 3,65 TB * 3 = 9 + 1,95 = **10,95 TB per year**
Total (5 years) => 18,25 TB * 3 = 54 + 0,75 = **54,75 TB in 5 years**

**Bandwidth**
**Ingress (inbound)**
Long URL = ~500 bytes
WPS = ~116 writes per seconds

Ing => 0,5 kb * 116 = **58 kb/s**

**Egress (outbound)**
Response Size => long URL + headers = 500 bytes + 200 bytes = 700 bytes = 0,7 kb

RPS => 11.600 reads per second

Eg => 7*10^-1 * 11,6*10^3 = 81,2*10^2 = 8.120 kb/s = **8,12 mb/s**