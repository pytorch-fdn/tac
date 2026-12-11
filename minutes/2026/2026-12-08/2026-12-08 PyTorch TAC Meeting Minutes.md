

## PyTorch Foundation

Minutes of the December 08, 2026 Technical Advisory Council Meeting

The Technical Advisory Council of the PyTorch Foundation (the "Foundation") met via LFX on December 08, 2026, at 7am PDT/10am EDT/4pm CEST.  The TAC meeting is scheduled every second Tuesday of every month at 7am PT/10am ET/4pm CET.  

* The meeting recording can be found [here](https://zoom.us/rec/share/Unzm8KCyx9x3zZFLSemxPEyuU2S8d-1CzrIHN5HhfIWAk8aIds90SQVNxDBGo8Ci.BaUm7gT7SrPaJZ9R). 

**The following voting representatives attended the meeting:**   
**(11 are needed for quorum)** 

- [x] Thomas Viehmann \- TAC Chair (Lightning AI)  
- [x] Milos Puzovic \- TAC Vice Chair (ARM)  
    
- [x] Claudio Basile (Google Cloud)  
- [x] Eikan Wang \- Ecosystem Working Group Co-Chair (Intel)  
- [x] Eyal Lantzman (Nscale)   
- [ ] Gregory Chanan (Meta)  
- [ ] Jeff Daily (AMD)  
- [x] Jing Zhu (Cambricon)   
- [x] Joseph Groenenboom \- Ecosystem Working Group Co-Chair (Red Hat/IBM)   
- [ ] Mert Hidayetoglu (Snowflake)  
- [x] Piotr Bialecki (NVIDIA)  
- [ ] Ryan Wang (Nebius)   
- [ ] Shauheen Zahirazami (AWS)  
- [ ] Shuying Sun (Shopify)  
- [ ] Tao Ma (Alibaba Cloud)   
- [x] Yikun Jiang (Huawei)  
- [ ] Weizhu Chen \- Gold Member Representative (Microsoft)  
    
- [ ] Alban Desmaison \- PyTorch Project Representative (Meta)  
- [ ] Jongsok Choi \- Helion Project Representative (Meta)  
- [x] Luc Georges \- Safetensors Project Representative (Hugging Face)   
- [x] Olatunji Ruwase \- DeepSpeed Project Representative (Snowflake)  
- [ ] Robert Nishihara \- Ray Project Representative (Anyscale)  
- [ ] Simon Mo \- vLLM Project Representative (Inferact)

**The following alternate voting representatives attended the meeting:**  

- [ ] Andrew Wafaa (ARM)  
- [ ] Ashok Emani (Intel)  
- [x] Dave Grove (Red Hat/IBM)   
- [ ] Davide Italiano (Meta)   
- [ ] Fengchun Hua (Huawei)  
- [ ] Michael Ruberry (NVIDIA)  
- [ ] Michael Voznesensky (Google Cloud)  
- [ ] Niles Burbank (AMD)  
- [x] Sanghong Li (Alibaba Cloud)   
- [ ] Sundar Ranganathan (AWS)  
- [x] Richard Bian \- vLLM Project (Inferact)  
- [ ] Lysandre Debut \- Safetensors Project (Hugging Face)   
- [ ] Minjia Zhang \- DeepSpeed Project (University of Illinois Urbana-Champaign)

**The following PyTorch Working Group Leads attended the meeting:**

- [ ] Andrea Frittoli \- Multi-Cloud Working Group Lead (IBM)   
- [ ] Chris Hoge \- Ecosystem Working Group Co-Chair (NVIDIA)  
- [x] George Chellapa \- OSPO & Academic Outreach Working Group Co-Chair (NVIDIA)   
- [ ] Nikita Shulga \- Security Working Group Lead (Meta)  
- [x] Sumantro Mukherjee \- OSPO & Academic Outreach Working Group Co-Chair (Red Hat)   
- [x] Zesheng Zong \- Accelerator Integration Working Group Lead (Huawei)

**The following personnel from The Linux Foundation attended the meeting:**

- [ ] Mark Collier, PyTorch Executive Director  
- [x] Michelle Roth, Program Manager  
- [ ] Regina Nkenchor, Program Manager  
- [x] Naomi Washington, Sr. Program Manager  
- [ ] Ana Jimenez, OSPO Support  
- [ ] Jennifer Bly, Marketing Director  
- [x] Ebba Simpson, Marketing  
- [ ] Deb Giles, Event Director, LF Projects  
- [ ] Thanh Ha, IT  
- [ ] Ryan Aslett, IT  
- [x] Mick Tarsel, IT

**The following other individuals attended the meeting:**

* Andrey Talman (Meta)  
* Ankit Patel (NVIDIA)  
* Arijit Mukhopadhyay (AMD)   
* Arkadip Maitra (Red Hat)   
* Chandra Mohan Singh Negi (Siemens)  
* David vonThenen  
* Eddie Yan (NVIDIA)  
* Krishna Kalyan (NVIDIA)   
* Prabha Ganapathy (AWS)   
* Ricardo Aravena (Nunchux AI)   
* Rodrigue Rizk (USD)   
* Tao Zhang (Dell)   
* Vivek Goyal (Red Hat)   
* Yuan Binhang (AReaL) 

**Call to Order**  
Thomas Viehmann shared the antitrust policy outlined in the meeting deck and called the meeting to order. Michelle Roth recorded the minutes.

**Agenda & Reminders**  
Viehmann reviewed the agenda, remaining 2026 meeting schedule, and upcoming 2027 meetings.  
                    
**Roll Call and TAC Representative List**  
Viehmann reviewed the TAC Voting Representative list, noting no changes.

**Foundation Updates**

* Viehmann highlighted that the updated project lifecycle received approval from the TAC and Governing Board, and that the GitHub readme and application template have been updated accordingly. Viehmann discussed how the existing hosted projects could fit into the new project stages, and asked the TAC to think about the best fit over the next week.   
* Viehmann reviewed upcoming events, noting that the major conferences for 2027 have been announced. 

**Working Group Updates**

* CI Working Group \- Mick Tarsel  
  * Tarsel gave an update on the CI Working Group, noting that:  
    * AWS Spend: October costs for the Foundation AWS account were \$414,000.  
    * Credits & Budget: Remaining AWS credits total roughly \$1.16 million.  
    * Runner Allocation: 35% allocated to Foundation account (excluding Inductor jobs).   
    * OSDC CI & Optimizations: Continuing to optimize costs and improve cluster sizing.  
    * Costs: Tarsel reviewed YTD costs by architecture and hardware.   
* Ecosystem Working Group \- Eikan Wang  
  * Wang gave an update on recent ecosystem activities, highlighting:  
    * Upcoming reviews: several projects are undergoing regular 6 month reviews.   
    * No new project applications this month.   
* Accelerator Integration Working Group \- Zesheng Zong  
  * Zong gave an update on recent activities, highlighting:  
    * Added collector, indexing for GitHub references.  
    * Enabled downstream RC reporting.  
    * Additional test refactoring.   
* Security Working Group \- Nikita Shulga  
  * Viehmann noted that Nikita Shulga was not in attendance but had provided an update:    
    * 18 issues were reported in the last 30 days with 34 closed.   
    * Weekly triage meeting \- open to anyone  
* OSPO & Academic Outreach Working Group \- George Chellapa/Sumantro Mukherjee  
  * Chellapa noted that:   
    * Blog on CURIOSS published.  
    * Funding allocated by PyTorch Foundation Governing Board to support WG efforts in 2027\. 

**Open Discussion**  
●      Viehmann noted that the election for TAC chair/vice chair will open at the January TAC meeting, and asked folks to think about nominees. 

**Adjournment**  
Viehmann thanked all attendees for their time and participation and formally closed the meeting. 

**Next Meeting**  
The next TAC meeting is scheduled for Tuesday, January 12 2026, at 7am PDT/10am EDT/4pm CEST. 

**Action Items**

* TAC to think about how existing hosted projects best fit into the new project lifecycle stages. 

