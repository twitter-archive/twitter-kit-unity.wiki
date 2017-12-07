The Twitter Kit Composer is a lightweight composer which lets users compose Tweets from within your application. To start the composer call the :code:`Twitter.Compose` method passing in a valid :code:`TwitterSession`.

.. code-block:: c#

  using TwitterKit.Unity;
  ...

  public void StartComposer(TwitterSession session, String imageUri) {
	Twitter.Compose (session, imageUri, "My new high score!", new string[]{"#SpaceShooter"},
		(string tweetId) => { UnityEngine.Debug.Log ("Tweet Success, tweetId = " + tweetId); },
		(ApiError error) => { UnityEngine.Debug.Log ("Tweet Failed " + error.message); },
		() => { Debug.Log ("Compose cancelled"); }
	);
  }


Related Documents
-----------------

* `Composer for Android <https://github.com/twitter/twitter-kit-android/wiki/Compose-Tweets>`__
* `Composer for iOS <https://dev.twitter.com/twitterkit/ios/compose-tweets>`