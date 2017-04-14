`def create_tcp_socket() :
    try :
        sock = socket(AF_INET, SOCK_STREAM)
        sock.setsockopt(SOL_SOCKET, SO_REUSEADDR, 1)
        print('Socket이 생성되었습니다.')
    except error as msg :
        print '소켓 생성 실패. Error Code : ',; print str(msg[0]),; print "Message ",; print str(msg[1])
        sys.exit()

    try :
        sock.bind(ADDR)
    except error as msg :
        print 'bind 실패 Error Code : ',; print str(msg[0]); print "Message "; print str(msg[1])
        sys.exit()

    try :
        sock.listen(LISTEN_NUMBER)

    except error as msg :
        print 'LISTEN 실패.'
        sys.exit()

    return sock`