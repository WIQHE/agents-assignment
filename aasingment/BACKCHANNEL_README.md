# Backchannel Filtering in Voice Agent

## Overview

This voice agent implements intelligent backchannel filtering to distinguish between genuine user interruptions and conversational acknowledgments (backchannels) like "yeah", "hmm", and "okay".

## How It Works

### What are Backchannels?

Backchannels are short verbal acknowledgments that listeners use to show they're paying attention without intending to interrupt the speaker. Common examples include:
- "yeah"
- "hmm"
- "okay"
- "ok"
- "uh-huh"
- "right"

### Filtering Logic

The agent uses a context-aware filtering system that operates **only while the agent is speaking**:

1. **When the agent is speaking:**
   - User utterances are analyzed in real-time
   - If the utterance contains ONLY soft words (backchannels), it's ignored
   - If the utterance contains an interrupt command or additional speech, it interrupts the agent

2. **When the agent is NOT speaking:**
   - All user speech is processed normally
   - No backchannel filtering is applied

### Configuration

The backchannel behavior is configured in `src/agent.py` via the `AgentSession` parameters:

```python
session = AgentSession(
    # ... other parameters ...
    soft_words={"yeah", "hmm", "okay", "ok"},
    interrupt_commands={"stop", "wait", "no"},
)
```

#### Soft Words
Words in the `soft_words` set are treated as backchannels when:
- The agent is currently speaking
- The user's utterance contains ONLY these words
- No interrupt command is present

#### Interrupt Commands
Words in the `interrupt_commands` set will ALWAYS interrupt the agent, even if they appear alongside soft words.

## Example Scenarios

### Scenario 1: Pure Backchannel (Ignored)
```
Agent: "So the weather today is going to be sunny..."
User: "yeah"
Result: Agent continues speaking (backchannel ignored)
```

### Scenario 2: Multiple Backchannels (Ignored)
```
Agent: "The temperature will reach 75 degrees..."
User: "okay hmm"
Result: Agent continues speaking (all words are backchannels)
```

### Scenario 3: Interrupt Command (Interrupts)
```
Agent: "And later in the evening..."
User: "stop"
Result: Agent stops and listens to user
```

### Scenario 4: Backchannel + Interrupt Command (Interrupts)
```
Agent: "The forecast shows..."
User: "yeah stop"
Result: Agent stops (interrupt command present)
```

### Scenario 5: Real Speech (Interrupts)
```
Agent: "Tomorrow will be..."
User: "tell me more"
Result: Agent stops (not a pure backchannel)
```

### Scenario 6: Backchannel When Agent Not Speaking (Processed)
```
Agent: [silent, waiting for user]
User: "yeah"
Result: Processed as user input (no filtering when agent not speaking)
```

## Implementation Details

### Code Location
The backchannel filtering is implemented in the LiveKit Agents framework:
- **Configuration**: `src/agent.py` (lines 90-91)
- **Core Logic**: `livekit-agents/livekit/agents/voice/agent_activity.py` (lines 1187-1201)

### Key Algorithm Steps

1. **Text Normalization**:
   ```python
   text = transcript.strip().lower()
   clean_text = text.rstrip(".!?,;:")  # Remove trailing punctuation
   ```

2. **Interrupt Command Check**:
   ```python
   contains_cmd = any(cmd in text for cmd in interrupt_commands)
   ```

3. **Word-Level Analysis**:
   ```python
   words = [w.strip() for w in clean_text.split() if w.strip()]
   is_soft = all(word in soft_words for word in words) if words else False
   ```

4. **Decision**:
   ```python
   if is_soft and not contains_cmd:
       logger.info("ignoring backchannel while speaking: %r", text)
       return  # Don't interrupt
   ```

## Testing

A test script is provided to verify the backchannel filtering logic:

```bash
python test_backchannel.py
```

The test covers:
- ✓ Pure soft word utterances (should be ignored)
- ✓ Capitalization handling
- ✓ Punctuation handling
- ✓ Multiple backchannels together
- ✓ Interrupt commands (should interrupt)
- ✓ Mixed soft words + interrupt commands
- ✓ Real speech (should interrupt)
- ✓ Context awareness (agent speaking vs. not speaking)

## Customization

### Adding More Soft Words

To add more backchannel words, update the `soft_words` set:

```python
soft_words={"yeah", "hmm", "okay", "ok", "uh-huh", "right", "aha", "mmmhmm"}
```

### Adding More Interrupt Commands

To add more interrupt commands, update the `interrupt_commands` set:

```python
interrupt_commands={"stop", "wait", "no", "hold on", "pause"}
```

### Disabling Backchannel Filtering

To disable backchannel filtering entirely, set both to empty sets:

```python
soft_words=set(),
interrupt_commands=set(),
```

## Benefits

1. **Natural Conversation Flow**: Agent continues speaking when receiving acknowledgments
2. **Clear Interruption**: Users can still interrupt with explicit commands or full sentences
3. **Context-Aware**: Only filters during agent speech, preserving normal turn-taking
4. **Customizable**: Easy to adjust word lists for different use cases or languages

## Logging

When a backchannel is detected and filtered, it's logged at INFO level:
```
ignoring backchannel while speaking: 'yeah'
```

This helps with debugging and understanding the agent's behavior during conversations.
