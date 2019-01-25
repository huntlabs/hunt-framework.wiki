1. File upload
```d
@Action string upload() {
		string result;

        if (request.hasFile("file1"))
        {
        	auto file = request.file("file1");
            
            // Origin name: file.getName()
            // name: file.getSubmittedFileName()
            // path: file.getFile()
            
        	result = "successed";
        }
        else
        {
        	result = "failed";
        }

        return result;
}
```