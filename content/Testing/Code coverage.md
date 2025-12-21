measure percentage of code executed during testing
### Coverage criteria
metrics for measuring code coverage

- Statement coverage
	Have statements been called during testing
	(some code coverage tools use line coverage which measure base on line not statement)
	
- condition
	Have both true and false values of sub-expression with relation operators (`<`, `>`, `<=`, or `>=`), equation operators (`!=` or `==`), or logical negation operators (`!`) evaluated? 
	
		for those expressions with logical operators(`||` `&&`) second boolean sub-expression may not be evaluated based on the value of first sub-expression.
		ex) true && true false&&false is not enough

- decision//branch
	Has all possible path of each control structure been executed during the test?

		if(x>4){}else if(x==4){} else{} should be tested for x=5,x=4,x=3
- MC/DC
- Function Coverage
	Have functions been called during the testing


#### questions


### ??
- [ ] cyclomatic complexity

---
##### references
- https://www.mathworks.com/help/slcoverage/ug/types-of-code-coverage.html
- 
