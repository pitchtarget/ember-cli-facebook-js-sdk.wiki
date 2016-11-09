# Login Flow

This is an example of a component that handles getting a token.

```
import Ember from 'ember';

export default Ember.Component.extend({
    fb: Ember.inject.service(),
    storeToken(res){
        console.log('tokens', res);
        this.get('fb').api('/me/permissions').then((res=>{
            console.log('permissions', res);
        }));
    },
    actions:{
        connect(){
            this.get('fb').getLoginStatus().then(res=>{
                if (res.status !== "connected"){
                    this.get('fb').login('user_likes, user_friends, manage_pages').then(res=>{
                        this.storeToken(res);
                    });
                }
            }, (err)=>{
                window.console.log(err);
            });
        }
    }
});

```