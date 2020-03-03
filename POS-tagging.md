Mapping POS tags to their universal version which also includes correction of POS annotation mistakes.

we follow these steps:
1. extracting mistakes
1. automatic correction of mistakes
1. mapping old POS tags to the universal tag-set

List of our original POS tags:
 * ADJ(adjective)
    * AJP (positive)
    * AJCM (comparative)
    * AJSUP (superlative)
 * ADR (address term)
    * PRADR (pre-noun)
    * POSADR (post-noun)
 * ADV (adverb) 
    * SADV (genuine)
 * CONJ (coordinating conjunction) 
    * CONJ (conjunction)
 * IDEN (title) 
    * IDEN (title)
 * N (noun)
    * ANM (animate)     
    * IANM (inanimate) 
 * PART (particle) 
    * PART (particle)
 * POSNUM (post-noun modifier) 
    * POSNUM (post-noun modifier)
 * PR (pronoun)
    * SEPER (separate personal)
    * JOPER (enclitic personal)
    * DEMON (demonstrative) 
    * INTG (interogative) 
    * CREFX (common reflexive) 
    * UCREFX (noncommon reflexive)
    * RECPR (reciprocal)
 * PREM (pre-modifier)
    * EXAJ (exclamatory)
    * QUAJ (interrogative)
    * DEMAJ (demonstrative)
    * AMBAJ (ambiguous)
 * PRENUM (pre-noun numeral) 
    * PRENUM (pre-noun numeral)
 * PREP (preposition) 
    * PREP (preposition)
 * PSUS (pseudo-sentence) 
    * PSUS (pseudo-sentence)
 * PUNC (punctuation) 
    * PUNC (punctuation)
 * V (verb)
    * ACT (active) 
    * PAS (passive) 
    * MOD (modal)
 * SUBR (subordinating clause) 
    * SUBR (subordinating clause)
 * POSTP (postposition) 
    * POSTP (postposition)

List of Universal POS tags: (from [here](https://universaldependencies.org/guidelines.html))
 * NOUN (noun)
    * N_SING	
    * N_PL	
 * SCONJ (subordinating conjunction)	
    * CON	
 * ADP (adposition)
    * P	
    * PREV	
 * NUM (numeral)
    * NUM	
 * PRON	(pronoun)
    * PRO
 * PROPN (proper noun)	
 * PART (part)	
    * CLITIC	
 * PUNCT (punctuation)
    * DELM	
 * DET (determiner)
    * DET	
 * CCONJ (coordinating conjunction)	
    * CON	
 * VERB (verb)	
    * V_PP	
    * V_PRS	
    * V_PA	
    * V_SUB	
 * ADJ (adjective)
    * ADJ	
    * ADJ_CMPR	
    * ADJ_SUP	
    * ADJ_INO	
 * AUX (auxiliary)	
    * V_PRS	
    * V_AUX	
    * V_PA	
    * V_PP	
    * V_SUB	
 * ADV (adverb)
    * ADV	
    * ADV_LOC		
    * ADV_TIME	
    * ADV_COMP	
    * ADV_I	
    * ADV_NEG		
 * INTJ (interjection)
    * INT	
 * X (other)	
    * FW	
 * _	
    * _