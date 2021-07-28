Sending data together with events can be used to provide values that will then be used inside the effects or to update the context.

By default, all events are typed and you can send them by using the string notation (`send("UPDATE")`) or object notation (`send({ type: "UPDATE"})`). To augment an already typed event to include arbitrary data, you need to define it in the `schema`:

```typescript
const [machine, send] = useStateMachine({
  schema: {
    context: t<{time: number}>(),
    events: {
      STOP: t<{resetTime: Number}>()
    }
  },
  context: {time: 0},
  initial: 'idle',
  states: {
    idle: {
      on: {
        START: 'running',
      },
      effect({setContext, event}) {
        setContext(() => ({ time: event?.resetTime }));
      },
    },
    running: {
      on: {
        STOP: 'idle',
      },
      effect({ setContext }) {
        // ...
      }
    }
  },
});
```

**Note** that you don't need to declare all your events in the `schema`, only the ones you're adding arbitrary keys and values.



