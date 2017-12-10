Learning a little about OSX kernel and IOKit seems interesting.
Took some notes here incase I forget everything after a few days.

### foohid
Defines the driver, inherit from the IOService, implement the init, free, start, stop of the IOService.

Provides Create, Destroy, Send, List, Subscribe.
* start: just register the service
* stop: terminates and removes all virtual devices
* init: init a HID devices dictionary
* free: clear the HID dictionary
* create: copy the C strings into new OSStrings, allocate an instance of foohid_device, call the methods on foohid_device to set its serial number, IDs, etc..., store it into the dictionary
* send: initialize a memory buffer for report and let a foohid_device report the  descriptor

### foohid_device
Define a virtual IOHIDDevice [Document](https://developer.apple.com/documentation/kernel/iohiddevice?language=objc)

Provide methods to set serial number, device etc. And subscribe userClient and setReport.

### foohid_userclient
The user client that will be created when user space connects using IOServiceOpen.

Expose selectors to user space, call methods on the foohid driver.

* start: get the provider (foohid)
* externalMethod: get the function from dispatch table, and call the method. The dispatch table contains the static functions which calls the function on client instance.
* methodXXXXX: Read arguments from the arguments pointer, get the data from virtual memory address which maps to the physical address, finally call the foohid's method to report the descriptor to the virtual device.


In general, the flow is like:

`
user app -> connect to foohid -> instantialize a user client -> user app call scalar method on user client -> user client call method according to dispatch table, and call the foohid -> foohid call the kernel methods to create -> virtual device
`