A little-known quirk of the `addEventListener` method in the HTML DOM is that it discards duplicates.

```
let counter = 0;
function logMessage(e) {
    console.log(`${++counter} ${e.detail.text}`);
}

let sampleEvent = new EventTarget();

sampleEvent.addEventListener("message", logMessage);
sampleEvent.addEventListener("message", logMessage);

// This prints only one message!
sampleEvent.dispatchEvent(new CustomEvent("message",
    { detail: { text: "hello" } } ));

// This removes the (singular) event handler.
sampleEvent.removeEventListener("message", logMessage);

// No message!
sampleEvent.dispatchEvent(new CustomEvent("message",
    { detail: { text: "anybody there?" } } ));
```

This behavior is [part of the specification](https://dom.spec.whatwg.org/#add-an-event-listener):

> 1. If eventTarget’s event listener list does not contain an event listener whose type is listener‘s type, callback is listener‘s callback, and capture is listener‘s capture, then append listener to eventTarget‘s event listener list.

The new listener is added only if it doesn’t already exist on the target with the same type (event name), callback, and capture mode.

But what if you really want to be notified twice?

You will want to register two different function objects that both lead to the same underlying function. For example, you could wrap them inside separate functions.

```
let handler1 = function(e) { logMessage(e); };
let handler2 = function(e) { logMessage(e); };
sampleEvent.addEventListener("message", handler1);
sampleEvent.addEventListener("message", handler2);

⟦ ... ⟧

sampleEvent.removeEventListener("message", handler1);
sampleEvent.removeEventListener("message", handler2);
```

Or you could use a lambda.

```
let handler1 = e => logMessage(e);
let handler2 = e => logMessage(e);
```

Or you could use `bind()`.

```
let handler1 = logMessage.bind();
let handler2 = logMessage.bind();
```

Normally, `bind()` is used to bind to the current `this`. Here, we bind to nothing since `logMessage` doesn’t use `this` anyway. Each bind produces a new function object, so they are considered distinct callbacks for the purpose of `addEventListener` duplicate removal.

Note that in all cases, if you want to remove the handler later, you need to remember it so that you can pass it to `removeEventListener`.

- ![](https://devblogs.microsoft.com/oldnewthing/wp-content/uploads/sites/38/letter-avatar/d0816b8aa3e1f2a131a7f3e73b2571cd.svg) .comment-author .vcard <span class="author-name" <cite class="fn">Neil Rashbrook</cite> </span> Neil Rashbrook <time pubdate datetime="2026-12-05T03:27:24-08:00"> </time> 15 hours ago 2 Copy link to comment by Neil Rashbrook <a href="javascript:void(0)" title="Collapse this comment"> Collapse comment by Neil Rashbrook </a> .comment-meta .commentmetadata I don’t know what that ⟦ ... is supposed to be, but it breaks the Atom feed (XML documents are not allowed to contain control characters). [Log in to Vote or Reply](https://devblogs.microsoft.com/oldnewthing/wp-login.php?redirect_to=https%3A%2F%2Fdevblogs.microsoft.com%2Foldnewthing%2F20261204-32%2F%3Fp%3D112926%2F%23comments) #comment-## .children
  - ![](https://devblogs.microsoft.com/oldnewthing/wp-content/uploads/sites/38/letter-avatar/d84ff6e7683f4ac9451e13daa4377d82.svg) .comment-author .vcard <span class="author-name" <cite class="fn">Richard Cox</cite> </span> Richard Cox <time pubdate datetime="2026-12-05T03:56:10-08:00"> </time> 15 hours ago 1 Copy link to comment by Richard Cox <a href="javascript:void(0)" title="Collapse this comment"> Collapse comment by Richard Cox </a> .comment-meta .commentmetadata It seems to be an escape (‘\x1b’), which is often ctrl-], rather than ‘]’. Typo? Until fixed RSS/atom is broken! [Log in to Vote or Reply](https://devblogs.microsoft.com/oldnewthing/wp-login.php?redirect_to=https%3A%2F%2Fdevblogs.microsoft.com%2Foldnewthing%2F20261204-32%2F%3Fp%3D112926%2F%23comments) #comment-##
- ![](https://devblogs.microsoft.com/oldnewthing/wp-content/uploads/sites/38/nsl_avatars/777c212f14a64cf5b26d444562d40a50-96x96.png) .comment-author .vcard <span class="author-name" <cite class="fn">Csaba Varga</cite> </span> Csaba Varga <time pubdate datetime="2026-12-04T22:26:54-08:00"> </time> December 4, 2026 0 Copy link to comment by Csaba Varga <a href="javascript:void(0)" title="Collapse this comment"> Collapse comment by Csaba Varga </a> .comment-meta .commentmetadata > Note that in all cases, if you want to remove the handler later, you need to remember it so that you can pass it to removeEventListener. One of the recent[*] nice DOM changes is that removeEventListener can take an AbortSignal inside its third parameter now. This doesn't just mean you can forget the handler reference and still be able to remove it later, but you can also add a bunch of event handlers with the same signal and remove them all with a single abort() call. It can simplify cleanup significantly. [*] "Recent" as in "happened in the last five years"....[Read more](javascript:void(0))> Note that in all cases, if you want to remove the handler later, you need to remember it so that you can pass it to removeEventListener. One of the recent[*] nice DOM changes is that removeEventListener can take an AbortSignal inside its third parameter now. This doesn’t just mean you can forget the handler reference and still be able to remove it later, but you can also add a bunch of event handlers with the same signal and remove them all with a single abort() call. It can simplify cleanup significantly. [*] “Recent” as in “happened in the last five years”. Truly recent developments usually aren’t implemented in all popular browsers yet, and if you have to polyfill it for some of your visitors, you may as well avoid the feature and have everyone run the same code path. [Read less](javascript:void(0)) [Log in to Vote or Reply](https://devblogs.microsoft.com/oldnewthing/wp-login.php?redirect_to=https%3A%2F%2Fdevblogs.microsoft.com%2Foldnewthing%2F20261204-32%2F%3Fp%3D112926%2F%23comments) #comment-##