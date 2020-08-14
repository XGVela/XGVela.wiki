[August 11, 2020 TSC Meeting Recording](https://zoom.us/rec/share/wNJRF5qv-X9LE5XP0HmCBa8gNMPeaaa81iQX_aALyx3fQFcGPSAZkLQOr6Brp15i?startTime=1597150713000)

# Topics of today:
* Mavenir introduce MTCIL architecture (@Sandeep)

# Minutes:

* questions raised about paas and telco paas based on Mavenir's introduction:
1. lack clear definition of paas and telco paas

   **[AP1] (with high priority):** xgvela tsc keep working on paas/telco paas/general paas definition


2. Mavenir's architecture is a good start point for xgvela but has overlap with onap, oss, caas

    **[AP2]:** will be further discussed based on [AP1] 

3. lack of standard interfaces and apis about paas

   **[AP3]:** interface/api should be a topic to be covered in future discussion (take a look at existing cncf interfaces/apis and adopt with them; should take care of the coordination with oss/bss/application)

4. tracing and logging with standard message/format/etc?

5. **[Azhar]:** volunteer to share a few slides help to clarify architecture and scope of paas/telco paas on next tsc meeting

6. responsibility domain, e.g. service mesh belongs to upper layer applications/NFs (app vendor) or lower layer paas layer (platform vendor)

    **[AP4]:** service mesh should be a topic to be covered (but firstly do [AP1] might help to give suggestions)

7. **[AP5]:** library should be a topic to be covered

# Roadmap:
>
> 1. Software architecture of xgvela (including paas/telco paas/general paas definition)
>
> 2. Detail discussion & implementation
>
>> 2.1 boundaries between ONAP and MTCIL and xgvela scope
>>
>> 2.2 service mesh
>>
>> 2.3 library
>>
>> 2.4 micro-service management 