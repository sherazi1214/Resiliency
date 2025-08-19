# Resiliency


**English:**
Resiliency is the ability of a system, network, or organization to continue operating even after failures, cyberattacks, or disasters.

**Urdu:**
Resiliency ka matlab hai system ki wo capability ke agar koi failure, cyber attack, ya natural disaster ho bhi jaye to system phir bhi chalti rahe aur quickly recover kar le.

## System Resiliency Components

### Redundancy

**English:** Having backup components (servers, storage, networks) to avoid single point of failure.

**Urdu:** Ek cheez fail ho jaye to doosri cheez instantly takeover kar le.


### High Availability (HA)

**English**: Systems designed to be always online (99.99% uptime).

**Urdu:** System lagbhag hamesha available ho.

### Fault Tolerance

**English**: Ability to run smoothly even when one component fails.

**Urdu:** Agar ek part fail bhi ho jaye to system disturb na ho.

### Disaster Recovery (DR)

**English:** Ability to restore data and services after disaster.

**Urdu:** Agar poora system crash ho jaye to backup se wapas lana.

## RAID (Redundant Array of Independent Disks)

**English:**
RAID is a data storage technology that combines multiple disks into one system to improve performance and provide redundancy.

**Urdu:**
RAID ek technique hai jo multiple hard drives ko combine karke ek storage system banata hai jo fast bhi hota hai aur secure bhi.

## RAID Levels (Common)

### RAID 0 (Striping)

**English:** Data split across multiple disks, very fast but no redundancy.

**Urdu:** Speed zyada, lekin agar ek disk crash ho gayi to sara data khatam.

### RAID 1 (Mirroring)

**English:** Data copied (mirrored) to two disks, very safe but expensive.

**Urdu:** Har data ki copy dusri disk par hoti hai, secure hai lekin storage cost double hoti hai.

### RAID 5 (Striping with Parity)

**English:** Data + parity distributed across disks, can tolerate 1 disk failure.

**Urdu:** Balanced performance aur security, ek disk fail ho jaye to data wapas aa jata hai.

### RAID 6 (Double Parity)

**English:** Similar to RAID 5 but can survive 2 disk failures.

**Urdu:** Zyada secure hai, do disks fail ho jayein tab bhi data recover ho jata hai.

### RAID 10 (1+0, Mirroring + Striping)

**English:** Combination of RAID 0 and RAID 1, fast and redundant, best for critical systems.

**Urdu:** Speed bhi high aur data secure bhi, lekin expensive.

## Power Resiliency

**English:**
Ensuring systems stay online even if power fails.

**Urdu:**
Power resiliency ka matlab hai agar electricity chali bhi jaye to system phir bhi chalta rahe.

### Components:

UPS (Uninterruptible Power Supply) → Short-term battery backup.

Generators → Long-term backup power.

Dual Power Supplies → Servers me 2 supplies hoti hain for redundancy.

## Alternate Physical Sites

**English:**
Organizations use alternate sites for business continuity if the primary site is destroyed or inaccessible.

**Urdu:**
Agar main office ya data center destroy ho jaye (fire, flood, attack), to company alternate site par kaam continue karti hai.

### Types of Sites:

### Cold Site

Empty site with power & network only.

 Urdu: Sirf jagah hoti hai, setup karne me time lagta hai.

### Warm Site

Hardware ready but data must be restored.

 Urdu: Systems installed hote hain, lekin data wapas load karna padta hai.

### Hot Site

Fully equipped with real-time data replication.

 Urdu: Live backup hota hai, instantly kaam start ho jata hai.

## Quick Comparison Table

#### Concept ------------------	English	-------------------------------------- Urdu

Resiliency ---------------	Ability to keep running after failure	------------Fail hone par bhi chalna

RAID 0--------------	Speed, no redundancy	----------------------------------Fast lekin risky

RAID 1-------------------	Mirroring, safe but costly	------------------------Secure lekin double cost

RAID 5----------------	Performance + 1 disk fault tolerance------------------------	Balanced aur secure

RAID 6-------------------	Survive 2 disk failures -----------------------------	Extra secure

RAID 10 -----------------------	Speed + redundancy ---------------------------	Best option lekin expensive

Power Resiliency	------------------UPS, Generators, Dual PS	---------------------Bijli chali jaye to bhi system chalta hai

Cold Site -----------------------	Empty, slow recovery --------------------------	Cheap lekin slow

Warm Site------------------------	Semi-ready, medium recovery----------------------	Balance

Hot Site -------------------------	Fully ready, instant recovery ----------------	Fastest lekin costly
