Welcome to the emmiter wiki!

event broadcast example 

var emiter = new Emitter();

var log1 = emiter.register("event_1", function () {
    console.log('test1')
});


var log2 = emiter.register("event_1", function () {
    console.log('test3')
});

emiter.execute("event_1");
log1.remove();

emiter.execute("event_1");


result should be 

test1

test3

test3

