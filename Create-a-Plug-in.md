# Create a Plug-in for Proteus
To create a plug-in for Proteus you must implement the [SplObserver interface of PHP](https://secure.php.net/manual/en/class.splobserver.php) and understand the mechanism behind it.

## Implementing the interface
There is only one method that you need to implement, it is called `update` and it has one parameter, the Plug-in manager. Inside this method you will have to call the `$pluginManager->getHook()` method and compare it to the hook where your code will work. The following snippet is a good starting point to write your plug-in:
    class myPlugin implements \SplObserver { //rename myPlugin to your choice
        public function update(\SplSubject $pluginManager) {
	    switch($pluginManager->getHook()) {
		case FIRST_HOOK: /* Condition Here*/; {
                    //Your Code Here
                } break;
	        case FEATURES_LOADED_HOOK: /* Condition Here*/; {
                    //Your Code Here
                } break;
		case CONTENTS_HOOK: /* Condition Here*/; {
                    //Your Code Here
                } break;
		case FIRST_HOOK: /* Condition Here*/; {
                    //Your Code Here
                } break;
		default: ;
	    }
        }
    }