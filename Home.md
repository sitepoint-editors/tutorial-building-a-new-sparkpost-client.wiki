
#### Explain some points:

* Mockery::mock(GuzzleClient::class) create fake class inherit from GuzzleClient

* When $client->createTransmission function called. In the request method of $client object which will call something like:
   * $response =  $this->client->request($method, $endpoint, [...]) # $this is point to $client.
       * $this->client point to $mock object. 
       * $response also point to $mock object.
   * $response->getBody()
       * Because we have: 
          ```
             $mock
            ->shouldReceive("getBody")
            ->andReturn(
                json_encode(["foo" => "bar"])
            );
          ```
         
          So getBody of $response = json_encode(["foo" => "bar"]).