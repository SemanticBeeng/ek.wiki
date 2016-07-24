## Domain Driven Design : Why, How and ... How Much? 

### Why 

At the foundation of this approach is the [[ubiquitous language]], a vocabulary and specific semantics commonly used in the business domain under work and/or the organization. Stakeholders use it to express concepts, rules, requirements, analyses, etc. 

To work smoothly with business stakeholders, the project team must

 * be fluent in the specific [[ubiquitous language]] 
 * establish high bandwidth communication
 * express the domain design in code in terms of of this language 

Sure, this is about the names of the variables but that is the superficial perspective.

A few finer points

1. For a regular enterprise "Customer" may have different meanings in different groups. For the Accouting department it is someone who pays biils. For the Marketing Department it is someone who satisfies the market criteria to be interested in a product the firm advertises.  

2. For a data science project the [[Customer Lifetime Value Analysis]] term implies a number of concepts which form the [[ubiquitous language]] in this case. But also, the definition of both "customer" and "value" need to be further defined and mapped to the enterprise data under governance/analysis.   

3. For a deeper scientific process, terms like [[stochastic process]], [[latent variable]] or [[Bayesian statistical inference]] are also critical terms in the [[ubiquitous language]]. A team without command of these terms cannot participate meaningfully. 

4. Last but not least, we think of the domain of technology and architecture as a business domain as well. From that perspective we use a well defined [[ubiquitous language]] to constrain the micro-architecture of the code with rules like 

> "Domain objects should be free of presentation logic"

or
> "Application controllers must only reference services, domain objects, business rules and business exceptions"

### How much and the benefits

The points above were meant to convince that DDD is of critical importance for the success of complex software projects.

If that failed then please listen to Eric Evans himself.

![DDD Contracts](img/DDD_09.png)

The "virtuous cycle" Eric is talking about means
 
  * Communication happens at high bandwidth: 
    * No longer the need to continuously pay the price of translating between business and technology languages
    * Knowledge exchanges happen in smaller increments, with almost no loss and are highly contextual - as opposed to documents or emails - which increases their value many fold. 
    * Almost no meetings
    * When the project ends, the organization is left with perennial knowledge which reduces the chances for ["The Big Rewrite!"](http://chadfowler.com/2006/12/27/the-big-rewrite.html) 
    
  * design in code tells the story of the business domain, from the UI and across all the layers of distributed applications.
  * efforts scale predictably  

### How 

#### Using wikis for structuring domain and project knowledge 
 
In most complex projects we use professional wikis to capture structured project/product knowledge.
We setup the wiki from the start and practice the language as it evolves. 

The vocabulary thus practiced electronically forms a conceptual web which weaves together:
 
 * requirements (documents, screens, specs, use cases, test cases)
 * business processes & rules
 * plans
 * meeting notes
 * code (designs, APIs, service definitions, etc).
 * data (dictionaries, schemas, glossaries)

and, of course, people. 

*Note*: Of particularly high value for big data analytics projects is proper [[big data governance]] practice and putting the domain vocabulary at the basis of all work makes data governance possible. 
 
#### Using [[literate programming]] to combine domain knowledge and code 

Another key practice is the use of [[literate programming]].
The original motivation was set by [Donald Knuth](https://en.wikipedia.org/wiki/Donald_Knuth), computer scientist, mathematician, and professor emeritus at Stanford University.

> Let us change our traditional attitude to the construction of programs: Instead of imagining that our main task is to instruct a computer what to do, let us concentrate rather on explaining to human beings what we want a computer to do.
source: http://www.literateprogramming.com/

Looking through the lens of [[Domain Driven Design]], [[literate programming]] provides us the means to link code with domain knowledge.
This significantly improves the design of code and reduces the need to re-document domain knowledge in multiple places because it is possible now to interlink.  

##### Examples of using [[literate programming]]
 * [Write An R Package Using Literate Programming Techniques](http://yihui.name/rlp/) for how to use Knittr to create well documented, [reproducible research](https://www.coursera.org/learn/reproducible-research) 
 * [Blog on Tut, the Markdown based documentation tool for Scala](http://underscore.io/blog/posts/2015/12/18/tut.html)
 * [Our way of studying & teaching category theory in Scala](https://github.com/SemanticBeeng/fpinscalabe/blob/master/src/main/scala/org/fp/studies/apply/operators/custom/package.scala#L94-L104)

### Tags
 * [[blogpost]] 
 
 
