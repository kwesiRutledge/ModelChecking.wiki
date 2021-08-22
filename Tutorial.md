This is an (in progress) tutorial for the library. It will hopefully include small examples that have been tested in [Go's playground](play.golang.org) and can easily be replicated.

# Transition Systems

We will assume a (finite) Transition System is described as is done in Definition 2.1 of Baier and Katoen. In fact, in the code the TransitionSystem object has the same components

```
type TransitionSystem struct {
	S          []TransitionSystemState
	Act        []string
	Transition map[TransitionSystemState]map[string][]TransitionSystemState
	I          []TransitionSystemState // Set of Initial States
	AP         []AtomicProposition
	L          map[TransitionSystemState][]AtomicProposition
}
```