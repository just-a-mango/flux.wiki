- **Triple parentheses in expressions || PARTIALLY WORKS**\
  Example:
  ```sh
  ((hello.uppercase).lowercase).title
  ```
  Current output:
  ```sh
  (hello.title)
  ```
  Expected output:
  ```sh
  Hello
  ```
  Current fix:
  ```sh
  (((hello.uppercase).lowercase).title)
  ```
