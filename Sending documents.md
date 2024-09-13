To send a document, you can either specify a link containing the document or specify object id, you can do this using the same method.
To get the object id, you can use the ```upload_media``` method. and then use the returned object id to send the document.


```python
>>> messenger.send_document(
        document="http://www.africau.edu/images/default/sample.pdf",
        recipient_id="255757xxxxxx",
        sender=0,
    )
```