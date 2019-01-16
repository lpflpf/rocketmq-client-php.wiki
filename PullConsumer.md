
## RocketMQ::PullConsumer
```php
class PullConsumer {
	public function __construct()
        public function setInstanceName($groupName)
	public function setNamesrvDomain($nameserver)
	public function setTopic($topic)
	public function start()
        /**
         * @return array(RocketMQ::MessageQueue)
         */
	public function getQueues()

        public function setNamesrvAddr($namesrvAddr)
        public function setGroup($group)
        public function pull (MessageQueue mq, string subExpression, int offset, int maxNums)
        public function pullBlockIfNotFound (MessageQueue mq, string subExpression, int offset, int maxNums)

        
}
```
