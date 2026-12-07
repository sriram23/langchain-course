# Building LangChain To Summarize Text

## Temperature
- Value range: 0 to 1
- 0 to 0.3 -> Factual reliable data
- 0.8 to 1 -> Creative data

## Code
```python
import os

from dotenv import load_dotenv
from langchain_core.prompts import PromptTemplate
from langchain_sarvam import ChatSarvam

load_dotenv()


def main():
    print("Hello from langchain-course!")
    information = """
    Sridhar Vembu (born 1968) is an Indian billionaire business magnate and the founder and former chief executive officer of the Zoho Corporation.[2] As per the Forbes list of India's 100 richest tycoons, dated October 8, 2025, Vembu and siblings are ranked 51st, with a net worth of US$6 billion.[3]

He was awarded India's fourth highest civilian award, the Padma Shri, in 2021.[4][5]

Personal life
Vembu was born in 1968 in a middle class Tamil Hindu family, in a village in Thanjavur district, Tamil Nadu.[6][7][citation needed ] He graduated with a bachelor's degree in Electrical Engineering from the Indian Institute of Technology, Madras in 1989, and earned his MS and PhD in Electrical Engineering from Princeton University in New Jersey.[6]

In 2026, a California court granted Vembu's estranged wife's request that he post US$1.7 billion bond in a divorce proceeding.[8] They have a son with autism.[9]

Career
Vembu started his professional career working for Qualcomm as a wireless engineer in San Diego, California, before moving to the San Francisco Bay Area. He has lived in San Jose and Pleasanton.[6]

In 1996, Vembu, along with two of his brothers, founded a software development house for network equipment providers called AdventNet.[6][10] The company was renamed Zoho Corporation in 2009, focusing on providing SaaS support to Customer relationship management services.[6][2] Vembu moved to Tenkasi, India in 2019.[11] As of 2020, he held an 88 per cent stake in the company. Forbes estimated his net worth at US$2.44 billion.[2][12] In 2021, Vembu was appointed to the National Security Advisory Board.[13] Despite being a unicorn, Zoho has been completely bootstrapped by Vembu and his co-founder Tony Thomas to avoid external influence.[14]

Social entrepreneurship
Vembu is noted[further explanation needed] for taking software and product development functions from urban centres into rural villages in India. His company, Zoho, established its offices in rural Mathalamparai, Tenkasi district, Tamil Nadu and in suburban Renigunta, Andhra Pradesh.[6][15] He moved from the Bay Area to Mathalamparai at this time.[16]

In 2004, he set up Zoho Schools[clarification needed] to provide vocational software development education to rural students as an alternative to formal university education.[17] A statement from the company states that 15 to 20 per cent of its engineers have no college degree, but have received vocational education from Zoho Schools.[6] In 2020, he announced a "rural school startup" focused on free primary education.[16][10]

Political views
A former Zoho product marketing manager resigned in October 2018 after a dispute with Vembu over the employee's post on the company's intranet discussion forum.[18] The employee stated that Vembu was hostile to him for criticising the Rashtriya Swayamsevak Sangh (RSS), a Hindu nationalist paramilitary organisation.[19][20]

In January 2020, Vembu met with criticism after he attended, as the guest of honour, a high-profile event organised by the RSS.[21][22][23] Vembu defended his participation as a matter of his personal choice.[24][25][26]

Honours
Vembu was awarded the 2019 Ernst & Young "Entrepreneur of the Year Award" in India.[27] He was also the recipient of the Padma Shri, India's fourth highest civilian honour, in 2021.[28] He was selected as CNN-News18 Indian of the Year 2022.[29] He was appointed to the National Security Advisory Board (NSAB) of India in 2021.[30][31]
    """
    summary_template = """
    give the information {information} about a person I want you to create:
    1. A short summary
    2. Two interesting facts about them
    """

    summary_prompt_template = PromptTemplate(
        # The list value should match the template literal
        input_variables=["information"], template=summary_template
    )

    llm = ChatSarvam(model="sarvam-105b", temperature=0)
    chain = summary_prompt_template | llm
    response = chain.invoke(input={"information": information})
    print(response.content)


if __name__ == "__main__":
    main()

```

## Output
```bash
python main.py 
Hello from langchain-course!

**1. Short summary**  
Sridhar Vembu (born 1968) is an Indian billionaire business magnate and the founder and former chief executive officer of Zoho Corporation. Educated at IIT Madras and Princeton University, he co-founded AdventNet in 1996, which became Zoho Corporation in 2009. He later relocated to the rural village of Mathalamparai in Tenkasi district, Tamil Nadu, shifting software development away from urban centres and establishing vocational Zoho Schools. He has received the Padma Shri (2021), serves on India’s National Security Advisory Board, and as of October 2025 ranks 51st on Forbes India’s list of the richest tycoons with a net worth of US$6 billion.

**2. Two interesting facts**  
- Zoho has remained completely bootstrapped by Vembu and co-founder Tony Thomas since its founding in 1996, with no outside investment, in order to avoid external influence despite the company’s unicorn status.  
- He moved from the San Francisco Bay Area to the rural village of Mathalamparai and set up Zoho offices and schools there; the company states that 15–20% of its engineers have no college degree but were trained through vocational education at Zoho Schools.
```


Reading: 
- [LangChain Expression Language (LCEL)](https://www.langchain.com/blog/langchain-expression-language)
- [Runnable](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable)
