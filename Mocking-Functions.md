# Mocking Functions with Jest

A common issue we face is having complex functions that make unit testing with Jest difficult, as well as API calls that may have restricted numbers and time delays we don't want to wait for while testing. 

The simplest example is to mock a function, consider `forEach` but our live code is a HUGE array we don't want to hit over and over.  
```
function forEach(items, callback) {
  for (let index = 0; index < items.length; index++) {
    callback(items[index]);
  }
}
```
we can mock the callback, and test it on a small array.
```
let mockFunction = jest.fn(x + 1);

forEach([0, 1,], mockFunction);
expect(mockFunction..mock.calls.length).toBe(2);
expect(mockCallback.mock.calls[0][0]).toBe(1);
```
Not as useful however. . .
## Mocking an API call or other Promise
Consider this Example, calling Axios to get a list of users 
```
// users.js
import axios from 'axios';

class Users {
  static all() {
    return axios.get('/users.json').then(resp => resp.data);
  }
}

export default Users;
```
We can Mock the Axios call, and make it respond how we expect, in order to test out module independently of the API.
```
// users.test.js
import axios from 'axios';
import Users from './users';

jest.mock('axios');

test('should fetch users', () => {
  const users = [{name: 'Bob'}];
  const resp = {data: users};
  axios.get.mockResolvedValue(resp);

  // or you could use the following depending on your use case:
  // axios.get.mockImplementation(() => Promise.resolve(resp))

  return Users.all().then(data => expect(data).toEqual(users));
});
```

This saved us hits to our Axios api and allowed a properly formatted response to be received by our module. 

## Useful Custom Matchers
```
// The mock function was called at least once
expect(mockFunc).toBeCalled();

// The mock function was called at least once with the specified args
expect(mockFunc).toBeCalledWith(arg1, arg2);

// The last call to the mock function was called with the specified args
expect(mockFunc).lastCalledWith(arg1, arg2);

// All calls and the name of the mock is written as a snapshot
expect(mockFunc).toMatchSnapshot();
```




