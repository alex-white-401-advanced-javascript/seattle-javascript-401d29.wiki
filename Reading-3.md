1. DEFINING AN ERROR-FIRST CALLBACK
   * The first argument of the callback is reserved for an error object. If an error occurred, it will be returned by the first err argument.
   * The second argument of the callback is reserved for any successful response data. If no error occurred, err will be set to null and any successful data will be returned in the second argument.

2. Understanding Jest Mocks
   * Mocking is a technique to isolate test subjects by replacing dependencies with objects that you can control and inspect.
   *The goal for mocking is to replace something we don’t control with something we do
   * The simplest way to create a Mock Function instance is with jest.fn()

test("returns undefined by default", () => {
  const mock = jest.fn();

  let result = mock("foo");

  expect(result).toBeUndefined();
  expect(mock).toHaveBeenCalled();
  expect(mock).toHaveBeenCalledTimes(1);
  expect(mock).toHaveBeenCalledWith("foo");
});

with jest expect, it is easy to test these calls