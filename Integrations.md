# Integrations

## Add configuration data as dependency.
Get `configd-injector` by clicking [here](https://github.com/cheikhshift/configd-injector).

## REST API
Here is a set of code samples showing how to download configuration data. Header `TOKEN` is retrieved from a config'd dashboard.

### Returned data 
The data returned from the rest API is in JSON format. The schema is as follows : 

	{
		"Config" : {} // later filled with your configuration data
	}

### Index

1. [PHP](#php)
2. [CURL](#curl)
3. [PYTHON](#python)
4. [JAVA](#java)
5. [RUBY](#ruby)

#### PHP

		// These code snippets use an open-source library. http://unirest.io/php
	$response = Unirest\Request::get("https://configd.gophersauce.com/get_configuration",
	  array(
	    "TOKEN" => "<required>"
	  )
	);

####  CURL

	curl --get --include 'https://configd.gophersauce.com/get_configuration' \
	  -H 'TOKEN: <required>'

#### PYTHON

	# These code snippets use an open-source library. http://unirest.io/python
	response = unirest.get("https://configd.gophersauce.com/get_configuration",
	  headers={
	    "TOKEN": "<required>"
	  }
	)

#### JAVA

	// These code snippets use an open-source library. http://unirest.io/java
	HttpResponse<JsonNode> response = Unirest.get("https://configd.gophersauce.com/get_configuration")
	.header("TOKEN", "<required>")
	.asJson();

#### RUBY

	# These code snippets use an open-source library. http://unirest.io/ruby
	response = Unirest.get "https://configd.gophersauce.com/get_configuration",
	  headers:{
	    "TOKEN" => "<required>"
	  }