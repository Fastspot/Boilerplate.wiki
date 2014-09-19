# Introduction
	
These are the general guidelines to follow when writing CSS at Fastspot. You may notice in older or existing projects where these practices aren't always followed. There is some flexibility in the guidelines as well, but it is meant as a way to achieve a common voice across projects. 


## Table of Contents

1. [Formatting](#formatting)
1. [Selectors](#selectors)
1. [Properties](#properties)
1. [LESS](#less)


## Formatting

- Always use hard tabs. This allows the individual developer to set their preferred tab spacing. 
- Each selector should be on its own line, ending in either a comma or an opening curly brace. 
- Property-value pairs should be on their own line, with one tab of indentation and an ending semicolon. 
- The closing curly brace should use the same level of indentation as the opening selector.

	```
	// bad
	.one, .two, .three {
		background: #fff;
		color: #000;
		}
		
	.one, .two, .three { background: #fff; color: #000; }
	
	// good
	.one,
	.two,
	.three {
		background: #fff;
		color: #000;
	}
	```

**[⬆ back to top](#table-of-contents)**


## Selectors

- Class selectors should always be used.
- Sibling, child, decedent and unqualified attribute selectors should be used only when absolutely necessary. 
- ID, element and overqualified selectors should never be used.

	```
	// bad
	#box {
		...
	}
	
	div {
		...
	}
	
	fieldset#name.error {
		...
	}
	
	// good
	.box {
		...
	}
	
	// acceptable
	.list > .item {
		...
	}
	
	[type="text"] {
		...
	}
	```
	
- Always use lower case characters combined with underscores when naming classes. Do not use dashes, camel case or pascal case.

	```
	// bad
	.largeBox,
	.LargeBox,
	.large-box {
		...
	}
	
	// good
	.large_box {
		...
	}
	```

**[⬆ back to top](#table-of-contents)**


## Properties 
 
- Always include a space after the colon and before the value.
- Always end in a semicolon.
- Always use double quotes.
- Always use leading zeros for decimal values, including in rgba().
- Always add a single space between multiple comma separated values.
- 0 values should not have units unless necessary, such as transition-duration.
- Line-heights should not have units unless necessary,such as specific pixel values.
- Do not pad parentheses with spaces.
- Do not use !important unless absolutely necessary.

	```
	// bad 
	.box {
		background:#fff;
		color:rgba( 0,0,0,.5 ) !important;
		font-family:Proxima Nova,sans-serif;
		line-height:1.5em;
		transition:color 0.5s,opacity 0.5s
	}
	
	// good
	.box {
		background: #fff;
		color: rgba(0, 0, 0, 0.5);
		font-family: "Proxima Nova", sans-serif;
		line-height: 1.5;
		transition: color 0.5s, opacity 0.5s;
	}
	```

**[⬆ back to top](#table-of-contents)**


## LESS

- Always use OOCSS naming conventions. Selectors should remain as shallow as possible. 
- Only nest selectors when using a parent selector to extend the namespace. There should only be one level of parent selector depth to avoid confusion over the generated selector.

	```
	// bad
	.container { 
		.header {
			.title {
				...
			}
			
			.subtitle {
				...
			}
		}
	}
	
	// bad
	
	.container {
		...
		
		&_header {
			...
			
			&_title {
				...
			}
			
			&_subtitle {
				...
			}
		}
	}
	
	// good
	
	.container {
		...
		
		&_header {
			...
		}
		
		&_title {
			...
			
			&:hover {
				...
			}
		}
		
		&_subtitle {
			...
		}
	}
	```

- Always nest media queries. This is easier to maintain as a document grow in length and complexity. 

	```
	// bad
	.header { ... }
	
	.body { ... }
	
	.footer { ... }
	
	@media @desktop {
		.header { ... }
		
		.body { ... }
		
		.footer { ... }
	}
	
	// good
	.header { 
		... 
		
		@media @desktop {
			...
		}
	}
	
	.body { 
		... 
		
		@media @desktop {
			...
		}
	}
	
	.footer { 
		... 
		
		@media @desktop {
			...
		}
	}
	```

**[⬆ back to top](#table-of-contents)**