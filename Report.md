# Assignment Task:-
Topic: Real Estate / Property Guide Bot

Tasks:

1- Find 2-3 real estate PDFs (property guides, RERA documents, housing market reports) and place them in data/
2- In rag_agent.py, modify the SYSTEM_PROMPT to act as a real estate advisor that:
Highlights key financial figures (prices, EMI, area) 
Lists pros and cons when comparing options
Adds "Legal Checklist:" for property transactions
3- In ingestion.py, switch to STRATEGY 3 (TokenTextSplitter) with chunk_size=250 tokens
4-In rag_agent.py, change TOP_K to 5 and TEMPERATURE to 0.1
5-Test with 3 real estate questions and document the results


# Test Query 1 
* Question:- what is the meaning of term real estate?
* Answer:- Real estate transactions typically include the purchase, sale, and development of land, whether for residential or non-residential buildings. The term also encompasses improvements made to the land, such as commercial and residential structures, roadways, and ports, all of which are fixed in location.

Sources:
- data\new hd on real estate.pdf (Page 8)
- data\new hd on real estate.pdf (Page 10)

# Test Query 2
* Question:- What is the history of real estate?
* Answer:- The history of real estate dates back to at least 1666, which is the oldest recorded use of the term "Real Estate." The word "real" in this context reflects the ancient and feudal preference for land and its ownership. It is believed that the term "real" may be derived from the Latin word for "king," as in the feudal system, the king was considered the owner of all land. People who occupied land paid rent to the king either directly or indirectly through lords, in the form of cash, goods, or services, including military service.

Before the establishment of property ownership, human ancestors lived as hunter-gatherers, moving with their food supplies and leaving only minimal traces of their lives, such as cave paintings and stone tools. The transition from this nomadic lifestyle to settled living and land ownership occurred gradually over a long period, from around 30,000 B.C. to 15,000 B.C.

Thus, the concept of real estate is deeply rooted in human history, evolving from the feudal system's land ownership and rent practices to the modern understanding of land and property as valuable assets.

Sources:
- [1] data\new hd on real estate.pdf (Page 3)

## Test query 3
* Question- What is FDI guidelines of real estate?
* Answer - The FDI (Foreign Direct Investment) guidelines for real estate in India are as follows:

1. FDI refers to investment made by foreign investors in a company in another country with the expectation of obtaining profits and participating in the management of the enterprise.

2. There is a ban on deployment/investment of FDI funds in real estate business. Specifically:
   - FDI is not allowed in Real Estate Business (Clause 6.1(g) of Circular 1 of 2012).
   - An NRI or PIO is not allowed to invest in a firm or proprietorship concern engaged in real estate business.

3. However, FDI up to 100% is allowed under the automatic route in the development of townships, housing, built-up infrastructure, and construction-development projects. This includes housing, commercial premises, hotels, resorts, hospitals, educational institutions, recreational facilities, and city and regional level infrastructure. The investment is subject to certain conditions.

4. The FDI policy is reviewed continuously and changes are notified through Press Notes by the Secretariat for Industrial Assistance (SIA), Department of Industrial Policy and Promotion (DIPP), and also by the Reserve Bank of India (RBI) under the Foreign Exchange Management Act, 1999 (FEMA).

5. The consolidated FDI policy is issued by the Department of Industrial Policy and Promotion, Ministry of Commerce and Industry, Government of India, and the relevant circular is Circular 1 of 2012, effective from April 10, 2012.

In summary, while direct investment in real estate business is prohibited, FDI is allowed in real estate development projects such as townships and housing under specified conditions.

Sources:
- data\new hd on real estate.pdf (Pages 55, 56)

## Observations:-
1- Answers are correct.
2- RAG Pipeline is working as correctly.
3- LLM generates grounded response using context.