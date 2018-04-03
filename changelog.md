
# Change Log for eventbus-mbassador


# [0.6.0.0](https://github.com/davidsowerby/eventbus-mbassador/tree/) (2018-04-03)

## Summary

- Update Kotlin, KayTee and API


## Issues closed
   None

## Detail

Update Kotlin, KayTee and API


---
---

# [0.5.0.0](https://github.com/davidsowerby/eventbus-mbassador/tree/0.5.0.0) (2018-01-10)

## Summary

- Provide bindings for MessageBus and EventBus.
- Fix [4](https://github.com/davidsowerby/eventbus-mbassador/issues/4) DefaultEventBusAutoSubscriber renamed MBassadorEventBusAutoSubscriber.  Fix [5](https://github.com/davidsowerby/eventbus-mbassador/issues/5) MBassadorEventBusAutoSubscriber just ignores unrecognised annotations.  Kotlin target 1.8
- See #81 Replaced build.gradle


## Issues closed

### Fixes
- [5](https://github.com/davidsowerby/eventbus-mbassador/issues/5) AutoSubscriber should not reject annotations
 

### Quality
- [4](https://github.com/davidsowerby/eventbus-mbassador/issues/4) Rename DefaultEventBusAutoSubscriber
 

### Documentation
- [6](https://github.com/davidsowerby/eventbus-mbassador/issues/6) Behaviour of SubscribeTo
 


## Detail

Provide bindings for MessageBus and EventBus.

No longer any need for MessageBusProvider and EventBusProivder as we can use the Guice Provider<MessageBus> and Provider<EventBus>
Also Fix [6](https://github.com/davidsowerby/eventbus-mbassador/issues/6), referencing SubscribeTo documentation


---

Fix [4](https://github.com/davidsowerby/eventbus-mbassador/issues/4) DefaultEventBusAutoSubscriber renamed MBassadorEventBusAutoSubscriber.  Fix [5](https://github.com/davidsowerby/eventbus-mbassador/issues/5) MBassadorEventBusAutoSubscriber just ignores unrecognised annotations.  Kotlin target 1.8


---

See #81 Replaced build.gradle

The contents are exactly as they were, but followed the same process as for krail-config, and the problem is cleared:

- Take a copy of build.gradle in gedit
- delete build.gradle
- copy  a "good" build.gradle (in this case from krail-config-api)
- cut and paste differences from gedit

Re-run and it worked.

Also tried just copying out to gedit, and pasting back in again, but that did not work


---
---

# [0.3.0.0](https://github.com/davidsowerby/eventbus-mbassador/tree/0.3.0.0) (2018-01-08)

## Summary

- Implemented against 0.10.0.0 of the API.
- Copied 'global' (singleton) elements from core Krail
- Initial commit


## Issues closed

### Fixes
- [1](https://github.com/davidsowerby/eventbus-mbassador/issues/1) KayTee build: Generate Change Log failed
 


## Detail

Implemented against 0.10.0.0 of the API.

Fix [1](https://github.com/davidsowerby/eventbus-mbassador/issues/1) MBassador updated. Implementation of publish element of API complete.  Supports message types of Object and BusMessage but could be extended to other types

Reduced parameterisation in the api


---

Copied 'global' (singleton) elements from core Krail


---

Initial commit

---
---
