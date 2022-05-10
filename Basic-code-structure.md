## For arduino code
### Draft 1
```
void setup() {
    /*User setup*/
    fsm_init();//initialize FSM
}

void loop() {
    /*User code*/
    fsm_update();
}
/* FSM code*/

/*
  Global scope (define in FSM for declare global variable)
*/
void (*fsm_state)(void); // use function pointer as state variable;
void fsm_setup(){
    fsm_state = &fsm_init_state;
}
void fsm_update(){
    (*fsm_state)();//call FSM state
}
/*State function section*/
void fsm_init_state_enter(){
  /*
    State's code
  */
    fsm_state = &fsm_init_state_update;//This line will automatically generate
}
void fsm_init_state_update(){
  /*
    State's code
  */
    // Note: transition consition sorted by hierachy
    if (transition_condition1){
        //transition action
         fsm_state = &next_state;//This line will automatically generate
    }
    else if (transition_condition2){
        //transition action
         fsm_state = &fsm_user_define_state_enter;//This line will automatically generate
    }

}

void fsm_user_define_state_enter(){
  /*
    State's code
  */
    fsm_state = &fsm_user_define_state_update;//This line will automatically generate
}
void fsm_user_define_state_update(){
  /*
    State's code
  */
    if (transition_condition1){
        //transition action
         fsm_state = &next_state;//This line will automatically generate
    }
    else if (transition_condition2){
        //transition action
         fsm_state = &next_state;//This line will automatically generate
    }
}
```

### Draft 2
```
void setup() {
    /*User setup*/
    fsm_init();//initialize FSM
}

void loop() {
    /*User code*/
    fsm_update();
}
/* FSM code*/

/*
  Global scope (define in FSM for declare global variable)
*/
void (*fsm_state)(void); // use function pointer as state variable;
bool fsm_enter_state_flag = true;
void fsm_setup(){
    fsm_state = &fsm_init_state;
}
void fsm_update(){
    (*fsm_state)();//call FSM state
}

/*State function section*/
void fsm_init_state(){
    
    /*Some setup code*/

    fsm_state = &next_state;//Should be unconditional transit (This line will automatically generate)
    fsm_enter_state_flag = true;
}


void fsm_user_define_state(){
    /* state's code */
    /* Static variable */
    if (fsm_enter_state_flag ){
        /*
        State's init code (Added by user, not auto generated)
        */
        fsm_enter_state_flag = false;
    }
    /* Update code section*/
    int a = sensorRead();
    
    /* Transition section */
    if (transition_condition1){
        //transition action
        fsm_state = &next_state;//This line will automatically generate
        fsm_enter_state_flag = true;//This line will automatically generate
    }
    else if (transition_condition2){
        //transition action
        fsm_state = &next_state;//This line will automatically generate
        fsm_enter_state_flag = true;//This line will automatically generate
    }
}

```

