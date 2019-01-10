```php
class RocketMQ::MessageQueue {
   public function getMessageQueueOffset()
   public function setMessageQueueOffset($offset)
   public function pull($tag, $size = 32)
}