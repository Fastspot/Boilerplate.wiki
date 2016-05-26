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
	
	
- Only group specific properties. All others should be ordered alphabetically. 
- Property groups should appear in a specific order:

1. LESS mixins
1. Dimensions
1. Positioning
1. Everything else


	```
	// bad
	.container {
		bottom: 0;
		color: red;
		.proxima_nova();
		font-weight: 700;
		height: 100%;
		left: 0;
		position: absolute;
		right: 0;
		top: 0;
		width: 100%;
		z-index: 1;
	}
	
	// good 
	.container {
		.proxima_nova();
		
		width: 100%;
		height: 100%;
		
		position: absolute;
		top: 0;
		right: 0;
		bottom: 0;
		left: 0;
		z-index: 1;
		
		color: red;
		font-weight: 700;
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


- Always nest media queries. This is easier to maintain as a document grows. 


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



Notes from Front End meeting:

.[component_name] <div/article/section>

.[component_name]_figure <figure>
.[component_name]_picture <picture>
.[component_name]_image <img>

.[component_name]_header <header>
.[component_name]_body <div>
.[component_name]_footer <footer>

.[component_name]_heading <h 1-6>
.[component_name]_heading_link <a>
.[component_name]_subheading <a>

.[component_name]_label <span> - contextual info
.[component_name]_category <span> - contextual info
.[component_name]_tag <span> - contextual info

.[component_name]_date <time>
.[component_name]_month <span>
.[component_name]_day <span>
.[component_name]_year <span>

.[component_name]_action <a/span> - view/watch/read/open

.[component_name]_description <div>
.[component_name]_description p <p>

.[component_name]_links
.[component_name]_link



.base_list_item_heading() {
	.font_size(20);
}

.short_news {

	.news_item {}

	.news_item_heading {
		.base_list_item_heading();
		.color_black;
	}
}

.long_news {

	.news_item {}

	.news_item_heading {
		.base_list_item_heading();
		.color_black;
		.font_size(30);
	}
}

.short_events {

	.events_item {}

	.events_item_heading {
		.base_list_item_heading();
		.color_red;
	}
}

.small_profile {
}
.small_profile_heading {
	.base_list_item_heading();
	.color_gray;
}