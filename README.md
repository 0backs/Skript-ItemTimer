<div align=center>
<img src="https://capsule-render.vercel.app/api?type=waving&height=180&color=0:fc958d,100:a7f6fa&text=ItemTimer&section=footer&reversal=false&textBg=false&fontColor=ffffff&fontSize=60"/>

#
아이템을 일정 기간동안 사용할 수 있도록 도와주는 스크립트입니다.
</div>

## 환경
##### Skript 2.14.3
##### skript-reflect 2.6.1

## 코드 리뷰
```java
options:
    hp: <##e78afa>

function ItemTimer_checkNbt(item: item) :: boolean:
    return false if (tag "ItemTimer_timespan" of nbt of {_item} isn't set)
    return true

function ItemTimer_startTimer(item: item) :: item:
    set {_data} to tag "ItemTimer_data" of nbt of {_item}
    set {_timespan} to now+("%{_data}% minute" parsed as timespan)
    set {_tag} to {_timespan} formatted as "yyMMddHHmmss"
    set {_str} to {_timespan} formatted as "yy년 MM월 dd일 HH시 mm분"
    set tag "ItemTimer_timespan" of nbt of {_item} to "%{_tag}%" parsed as int
    set {_lore::*} to uncolored lore of {_item}
    loop {_lore::*}:
        loop-value contains "이 아이템은" and "동안 사용이 가능 합니다."
        set line (loop-index parsed as int) of lore of {_item} to "{@hp}기간제 기능이 &f활성화 {@hp}되었습니다."
        set line (loop-index parsed as int)+1 of lore of {_item} to "{@hp}만료 기간 : &f%{_str}%"
        exit loop
    delete tag "ItemTimer_data" of nbt of {_item}
    return {_item}

function ItemTimer_main():
    create new section stored in {_section}:
        set {_now} to now formatted as "yyMMddHHmmss"
        set {_now} to "%{_now}%" parsed as int
        loop all players:
            set {_p} to loop-player
            loop all items in inventory of {_p}:
                set {_item} to loop-item
                ItemTimer_checkNbt({_item}) = true
                set {_data} to tag "ItemTimer_timespan" of nbt of {_item}
                {_data} <= {_now}
                remove {_item} from inventory of {_p}
                set {_display} to name of {_item} if (name of {_item} is set) else (type of {_item})
                send "&f%{_display}% {@hp}아이템의 사용 기간이 종료되어, 제거 되었습니다." to {_p}
            offhand tool of {_p} is set:
                set {_item} to offhand tool of {_p}
                ItemTimer_checkNbt({_item}) = true
                set {_data} to tag "ItemTimer_timespan" of nbt of {_item}
                {_data} <= {_now}
                set offhand tool of {_p} to air
                set {_display} to name of {_item} if (name of {_item} is set) else (type of {_item})
                send "&f%{_display}% {@hp}아이템의 사용 기간이 종료되어, 제거 되었습니다." to {_p}
    run section {_section} async

on every a second:
    ItemTimer_main()

on armor change:
    stop if (armor item is air)
    stop if (tag "ItemTimer_data" of nbt of armor item isn't set)
    set {_armor} to armor item
    set {_return.item} to ItemTimer_startTimer({_armor})
    set armor item to {_return.item}
    set {_display} to name of {_return.item} if (name of {_return.item} is set) else (type of {_return.item})
    send "&f%{_display}% {@hp}아이템의 기간제 기능이 활성화 되었습니다." to {_p}

on click:
    tool of player isn't air:
        stop if (tag "ItemTimer_data" of nbt of tool of player isn't set)
        set {_item} to tool of player
        set {_return.item} to ItemTimer_startTimer({_item})
        set tool of player to {_return.item}
        set {_display} to name of {_return.item} if (name of {_return.item} is set) else (type of {_return.item})
        send "&f%{_display}% {@hp}아이템의 기간제 기능이 활성화 되었습니다." to player
    offhand tool of player isn't air:
        stop if (tag "ItemTimer_data" of nbt of offhand tool of player isn't set)
        set {_item} to offhand tool of player
        set {_return.item} to ItemTimer_startTimer({_item})
        set offhand tool of player to {_return.item}
        set {_display} to name of {_return.item} if (name of {_return.item} is set) else (type of {_return.item})
        send "&f%{_display}% {@hp}아이템의 기간제 기능이 활성화 되었습니다." to player

command /기간제설정 [<string>]:
    description: 스크립트 명령어 입니다.
    usage: 명령어의 자세한 사용 방법은 (/기간제설정) 명령어로 확인이 가능 합니다.
    permission: skript.ItemTimer
    permission message: &c당신은 관리자가 아니므로 명령어의 접근이 제한 됩니다.
    trigger:
        arg 1 isn't set:
            send "{@hp}/기간제설정 (분) &7- 들고 있는 아이템에 기간제 기능을 설정 합니다." to player
            stop
        tool of player is air:
            send "&c기간제 기능을 설정할 아이템을 들고 입력해 주세요." to player
            stop
        set {_minutes} to arg 1 parsed as int
        {_minutes} isn't set:
            send "&c시간 입력은 숫자만 입력해 주세요." to player
            stop
        {_minutes} < 1:
            send "&c시간 입력은 최소 1분부터 입력해 주세요." to player
            stop
        set tag "ItemTimer_data" of nbt of tool of player to {_minutes}
        add "" to lore of tool of player
        add "{@hp}이 아이템은 &f%{_minutes}%분 {@hp}동안 사용이 가능 합니다." to lore of tool of player
        add "{@hp}아이템 사용 시, 기간제 기능이 &f활성화 {@hp}됩니다." to lore of tool of player
        send "{@hp}들고 있는 아이템에 기간제 기능을 설정 하였습니다." to player
```
