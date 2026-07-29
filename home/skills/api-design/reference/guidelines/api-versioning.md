# API versioning

API versioning is the practice of managing breaking changes to an API and ensuring that these changes are made without disrupting clients. A good API versioning strategy clearly communicates the changes made and allows API consumers to decide when to upgrade to the latest version at their own pace. For example, if we want to add a new feature or fix a bug in our API, we can create a new version and leave the old version unchanged. This way, clients who are not ready to upgrade can continue using the old version, while clients who want to take advantage of the new feature or bug fix can switch to the new version.

However, API versioning comes with drawbacks. It can increase maintenance costs and the complexity of an API, as multiple versions have to be supported, consistent and compatible. It frequently leads to confusion and fragmentation among our clients, as they have to keep track of which version they are using and what features or bugs are available in each version. Moreover, it makes our APIs less discoverable and usable, as clients have to know the exact version identifier to access the API.

## ⚠️ Avoid versioning if possible
API versioning is costly for both API consumers and developers. Don't implement versioning unless you really need to. Versioning is for those edge cases where you really can not extend the API.

Our default strategy is to make backwards-compatible changes instead of versioning the API.

## When to version an API

APIs are only to be versioned in the event of breaking changes. A breaking change is any change to our API that may cause client applications to fail. Breaking changes require the API consumer to rewrite their software to avoid problems. Breaking changes are obviously not a great experience for our consumers, so we should refrain from making breaking changes and versioning whenever possible. However, they’re sometimes inevitable. A breaking change could be:

* Changing the format of request or response data
* Changing the data type of a resource (like changing from a string to an integer)
* Changing the name of a resource
* Adding a new required field for client HTTP requests.
* Changing the behaviour of an interaction

## How to do API versioning

At times we find ourselves in a situation where our API will have to release a new version. Things will come up that need to be changed and can’t be addressed without a breaking change, such as major bugs, security vulnerabilities, or performance improvements. When creating a versioning strategy, one of the most important things we need to do is allow backward compatibility. We must keep older versions of our API active and supported so that consumers may use them until deciding to upgrade. All changes to our API, from small updates to new releases, should be made clear to clients/parties consuming those APIs.

### ✅ Use HTTP headers for versioning
Our versioned APIs are to accept an HTTP header `API-VERSION`. The value of this header should be of the format `v{d+}`.

For example:

          API-VERSION: v1
          API-VERSION: v2

## ✅ Update API documentation to reflect new versions

Keeping API documentation up-to-date is paramount for ensuring a seamless experience for developers. As APIs evolve with versions, it becomes crucial to reflect these changes in the documentation. Maintaining updated API documentation for new versions is not just a routine task; it's a commitment to providing developers with accurate, relevant, and easily understandable information. 

Here are some of the best practices for refreshing API documentation to align with new versions and we need to follow:

* **Update Endpoints and Parameters:** One of the primary focuses when refreshing API documentation is modifying endpoint URLs and updating parameter information. Developers rely on accurate documentation to craft effective requests, and any inconsistency can lead to confusion.
* **Highlight What's New:** Make it easy for other developers to identify what's new in the API version. Utilize markers, tags, or a dedicated "What's New" section to draw attention to the latest features or enhancements.
* **Address Deprecated Features:** In the spirit of progress, certain features or endpoints may become deprecated. Clearly communicate these changes in the documentation, offering alternatives or migration paths.
* **Release Notes and Changelog:** Include a section for release notes or a changelog summarizing the changes made in each version. This comprehensive overview aids developers in understanding the evolution of the API over time and facilitates a smooth transition between versions.
