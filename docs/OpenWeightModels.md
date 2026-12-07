# Local Models with Ollama - Open weight models

- `ollama pull gemma3:270m`
- `ollama run gemma3:270m`
- Ollama will be running on your local machine

## Code
```python
import os

from dotenv import load_dotenv
from langchain_core.prompts import PromptTemplate
from langchain_sarvam import ChatSarvam
from langchain_ollama import ChatOllama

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

    # llm = ChatSarvam(model="sarvam-105b", temperature=0)
    llm = ChatOllama(model="gemma3:270m", temperature=0, base_url="http://127.0.0.1:11434")
    chain = summary_prompt_template | llm
    response = chain.invoke(input={"information": information})
    print(response.content)


if __name__ == "__main__":
    main()

```

## Output

```
python main.py
Hello from langchain-course!
Here's a summary of Vembu and his life, including some interesting facts:

**Summary:**

Vembu, a billionaire business magnate and founder and former chief executive officer of the Zoho Corporation, is a highly accomplished Indian entrepreneur with a long and distinguished career in the software and product development industry. He is known for his entrepreneurial spirit, his ability to build and manage successful businesses, and his commitment to innovation and social responsibility. Vembu's life is marked by a blend of success, personal growth, and a deep understanding of the Indian business landscape.

**Interesting Facts:**

*   Vembu was born in 1968 in a middle-class Tamil Hindu family in Thanjavur, Tamil Nadu.
*   He graduated with a bachelor's degree in Electrical Engineering from the Indian Institute of Technology, Madras.
*   He earned his MS and PhD in Electrical Engineering from Princeton University in New Jersey.
*   In 2026, Vembu was awarded the Padma Shri in India, the highest civilian honour in the country.
*   He was selected as CNN-News18 Indian of the Year 2022.
*   Vembu was appointed to the National Security Advisory Board (NSAB) of India in 2021.
*   He was the recipient of the 2019 Ernst & Young "Entrepreneur of the Year Award" in India.
*   He was also the recipient of the Padma Shri in India in 2021.
*   He was selected as CNN-News18 Indian of the Year 2022.
*   He was appointed to the National Security Advisory Board (NSAB) of India in 2021.
*   He was the recipient of the 2019 Ernst & Young "Entrepreneur of the Year Award" in India.
*   He was the recipient of the Padma Shri in India in 2021.
*   He was selected as CNN-News18 Indian of the Year 2022.
*   He was appointed to the National Security Advisory Board (NSAB) of India in 2021.
*   He was the recipient of the 2019 Ernst & Young "Entrepreneur of the Year Award" in India.
*   He was the recipient of the Padma Shri in India in 2021.
*   He was selected as CNN-News18 Indian of the Year 2022.
*   He was appointed to the National Security Advisory Board (NSAB) of India in 2021.
*   He was the recipient of the 2019 Ernst & Young "Entrepreneur of the Year Award" in India.
*   He was the recipient of the Padma Shri in India in 2021.
*   He was selected as CNN-News18 Indian of the Year 2022.
*   He was appointed to the National Security Advisory Board (NSAB) of India in 2021.
*   He was the recipient of the 2019 Ernst & Young "Entrepreneur of the Year Award" in India.
*   He was the recipient of the Padma Shri in India in 2021.
*   He was selected as CNN-News18 Indian of the Year 2022.
*   He was appointed to the National Security Advisory Board (NSAB) of India in 2021.
*   He was the recipient of the 2019 Ernst & Young "Entrepreneur of the Year Award" in India.
*   He was the recipient of the Padma Shri in India in 2021.
*   He was selected as CNN-News18 Indian of the Year 2022.
*   He was appointed to the National Security Advisory Board (NSAB) of India in 2021.
*   He was the recipient of the 2019 Ernst & Young "Entrepreneur of the Year Award" in India.
*   He was the recipient of the Padma Shri in India in 2021.
*   He was selected as CNN-News18 Indian of the Year 2022.
*   He was appointed to the National Security Advisory Board (NSAB) of India in 2021.
*   He was the recipient of the 2019 Ernst & Young "Entrepreneur of the Year Award" in India.
*   He was the recipient of the Padma Shri in India in 2021.
*   He was selected as CNN-News18 Indian of the Year 2022.
*   He was appointed to the National Security Advisory Board (NSAB) of India in 2021.
*   He was the recipient of the 2019 Ernst & Young "Entrepreneur of the Year Award" in India.
*   He was the recipient of the Padma Shri in India in 2021.
*   He was selected as CNN-News18 Indian of the Year 2022.
*   He was appointed to the National Security Advisory Board (NSAB) of India in 2021.
*   He was the recipient of the 2019 Ernst & Young "Entrepreneur of the Year Award" in India.
*   He was the recipient of the Padma Shri in India in 2021.
*   He was selected as CNN-News18 Indian of the Year 2022.
*   He was appointed to the National Security Advisory Board (NSAB) of India in 2021.
*   He was the recipient of the 2019 Ernst & Young "Entrepreneur of the Year Award" in India.
*   He was the recipient of the Padma Shri in India in 2021.
*   He was selected as CNN-News18 Indian of the Year 2022.
*   He was appointed to the National Security Advisory Board (NSAB) of India in 2021.
*   He was the recipient of the 2019 Ernst & Young "Entrepreneur of the Year Award" in India.
*   He was the recipient of the Padma Shri in India in 2021.
*   He was selected as CNN-News18 Indian of the Year 2022.
*   He was appointed to the National Security Advisory Board (NSAB) of India in 2021.
*   He was the recipient of the 2019 Ernst & Young "Entrepreneur of the Year Award" in India.
*   He was the recipient of the Padma Shri in India in 2021.
*   He was selected as CNN-News18 Indian of the Year 2022.
*   He was appointed to the National Security Advisory Board (NSAB) of India in 2021.
*   He was the recipient of the 2019 Ernst & Young "Entrepreneur of the Year Award" in India.
*   He was the recipient of the Padma Shri in India in 2021.
*   He was selected as CNN-News18 Indian of the Year 2022.
*   He was appointed to the National Security Advisory Board (NSAB) of India in 2021.
*   He was the recipient of the 2019 Ernst & Young "Entrepreneur of the Year Award" in India.
*   He was the recipient of the Padma Shri in India in 2021.
*   He was selected as CNN-News18 Indian of the Year 2022.
*   He was appointed to the National Security Advisory Board (NSAB) of India in 2021.
*   He was the recipient of the 2019 Ernst & Young "Entrepreneur of the Year Award" in India.
*   He was the recipient of the Padma Shri in India in 2021.
*   He was selected as CNN-News18 Indian of the Year 2022.
*   He was appointed to the National Security Advisory Board (NSAB) of India in 2021.
*   He was the recipient of the 2019 Ernst & Young "Entrepreneur of the Year Award" in India.
*   He was the recipient of the Padma Shri in India in 2021.
*   He was selected as CNN-News18 Indian of the Year 2022.
*   He was appointed to the National Security Advisory Board (NSAB) of India in 2021.
*   He was the recipient of the 2019 Ernst & Young "Entrepreneur of the Year Award" in India.
*   He was the recipient of the Padma Shri in India in 2021.
*   He was selected as CNN-News18 Indian of the Year 2022.
*   He was appointed to the National Security Advisory Board (NSAB) of India in 2021.
*   He was the recipient of the 2019 Ernst & Young "Entrepreneur of the Year Award" in India.
*   He was the recipient of the Padma Shri in India in 2021.
*   He was selected as CNN-News18 Indian of the Year 2022.
*   He was appointed to the National Security Advisory Board (NSAB) of India in 2021.
*   He was the recipient of the 2019 Ernst & Young "Entrepreneur of the Year Award" in India.
*   He was the recipient of the Padma Shri in India in 2021.
*   He was selected as CNN-News18 Indian of the Year 2022.
*   He was appointed to the National Security Advisory Board (NSAB) of India in 2021.
*   He was the recipient of the 2019 Ernst & Young "Entrepreneur of the Year Award" in India.
*   He was the recipient of the Padma Shri in India in 2021.
*   He was selected as CNN-News18 Indian of the Year 2022.
*   He was appointed to the National Security Advisory Board (NSAB) of India in 2021.
*   He was the recipient of the 2019 Ernst & Young "Entrepreneur of the Year Award" in India.
*   He was the recipient of the Padma Shri in India in 2021.
*   He was selected as CNN-News18 Indian of the Year 2022.
*   He was appointed to the National Security Advisory Board (NSAB) of India in 2021.
*   He was the recipient of the 2019 Ernst & Young "Entrepreneur of the Year Award" in India.
*   He was the recipient of the Padma Shri in India in 2021.
*   He was selected as CNN-News18 Indian of the Year 2022.
*   He was appointed to the National Security Advisory Board (NSAB) of India in 2021.
*   He was the recipient of the 2019 Ernst & Young "Entrepreneur of the Year Award" in India.
*   He was the recipient of the Padma Shri in India in 2021.
*   He was selected as CNN-News18 Indian of the Year 2022.
*   He was appointed to the National Security Advisory Board (NSAB) of India in 2021.
*   He was the recipient of the 2019 Ernst & Young "Entrepreneur of the Year Award" in India.
*   He was the recipient of the Padma Shri in India in 2021.
*   He was selected as CNN-News18 Indian of the Year 2022.
*   He was appointed to the National Security Advisory Board (NSAB) of India in 2021.
*   He was the recipient of the 2019 Ernst & Young "Entrepreneur of the Year Award" in India.
*   He was the recipient of the Padma Shri in India in 2021.
*   He was selected as CNN-News18 Indian of the Year 2022.
*   He was appointed to the National Security Advisory Board (NSAB) of India in 2021.
*   He was the recipient of the 2019 Ernst & Young "Entrepreneur of the Year Award" in India.
*   He was the recipient of the Padma Shri in India in 2021.
*   He was selected as CNN-News18 Indian of the Year 2022.
*   He was appointed to the National Security Advisory Board (NSAB) of India in 2021.
*   He was the recipient of the 2019 Ernst & Young "Entrepreneur of the Year Award" in India.
*   He was the recipient of the Padma Shri in India in 2021.
*   He was selected as CNN-News18 Indian of the Year 2022.
*   He was appointed to the National Security Advisory Board (NSAB) of India in 2021.
*   He was the recipient of the 2019 Ernst & Young "Entrepreneur of the Year Award" in India.
*   He was the recipient of the Padma Shri in India in 2021.
*   He was selected as CNN-News18 Indian of the Year 2022.
*   He was appointed to the National Security Advisory Board (NSAB) of India in 2021.
*   He was the recipient of the 2019 Ernst & Young "Entrepreneur of the Year Award" in India.
*   He was the recipient of the Padma Shri in India in 2021.
*   He was selected as CNN-News18 Indian of the Year 2022.
*   He was appointed to the National Security Advisory Board (NSAB) of India in 2021.
*   He was the recipient of the 2019 Ernst & Young "Entrepreneur of the Year Award" in India.
*   He was the recipient of the Padma Shri in India in 2021.
*   He was selected as
```

