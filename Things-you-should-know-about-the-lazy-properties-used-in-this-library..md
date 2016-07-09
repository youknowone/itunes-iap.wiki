**Note:** This is not a criticism of the library or the authors. I'm _very_ thankful for their work on this library. It saved me a lot of time and effort.

This library uses something called a `lazy_property`. In simple words, an object property is not guaranteed to be there at all times. It will only work _if_ the object has it. Otherwise it will raise an `AttributeError` exception.

To get around it and handle it gracefully you can use the following pattern:

    # added for context so you know where things come from:    
    with itunesiap.env.review:
        request = itunesiap.Request(raw_receipt, ITUNES_PASSWORD)
        response = request.verify()

        newest_receipt = response.receipt.last_in_app

        # initialize a variable as None
        cancellation_date = None

        # then check if the key exists in the dictionary representation of the Receipt object.
        if newest_receipt._.get('cancellation_date'):
            try:
                # if the key exists then get it as a property.
                # NOT as a key because the property returns a Python datetime object.
                # Keys will return Strings for datetimes.
                cancellation_date = newest_receipt.cancellation_date
            except AttributeError as e:
                logger.exception(e)


#### Summary

Always check if the property exists by seeing if the Receipt object will return a value for the key through the field `_`. If it exists then use the property to get the value because the library will format and load the date into native Python types. 

I hope this helps you in some way or manner.
