# Let's talk about Internals!
What happens after calling a write operation through the client? How are messages serialized and transfered over the network? I will try to answer these questions and more in this article.

# Serialization
Let's take a look at serialization first. Messages are transmitted as binary data.